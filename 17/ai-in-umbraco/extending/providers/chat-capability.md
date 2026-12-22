---
description: >-
    Implement the chat capability for your custom provider.
---

# Chat Capability

The chat capability enables conversational AI features. Implement it by extending `AIChatCapabilityBase<TSettings>`.

## Base Class

{% code title="AIChatCapabilityBase.cs" %}

```csharp
public abstract class AIChatCapabilityBase<TSettings>(IAIProvider provider)
    : AICapabilityBase<TSettings>(provider), IAICapability<TSettings>, IAIChatCapability
    where TSettings : class
{
    // Override this (or CreateClientAsync) to create an IChatClient
    protected virtual IChatClient CreateClient(TSettings settings, string? modelId) { /* ... */ }

    // Override this for an async variant
    protected virtual Task<IChatClient> CreateClientAsync(
        TSettings settings, string? modelId, CancellationToken cancellationToken = default) { /* ... */ }

    // Implement this: Return available models
    protected abstract Task<IReadOnlyList<AIModelDescriptor>> GetModelsAsync(
        TSettings settings,
        CancellationToken cancellationToken = default);
}
```

{% endcode %}

## Basic Implementation

{% code title="MyChatCapability.cs" %}

```csharp
using Microsoft.Extensions.AI;
using Umbraco.AI.Core.Models;
using Umbraco.AI.Core.Providers;

public class MyChatCapability : AIChatCapabilityBase<MyProviderSettings>
{
    public MyChatCapability(IAIProvider provider) : base(provider) { }

    protected override IChatClient CreateClient(MyProviderSettings settings, string? modelId)
    {
        return new MyChatClient(settings, modelId ?? "default-model");
    }

    protected override Task<IReadOnlyList<AIModelDescriptor>> GetModelsAsync(
        MyProviderSettings settings,
        CancellationToken cancellationToken = default)
    {
        var models = new List<AIModelDescriptor>
        {
            new(new AIModelRef(Provider.Id, "model-v1"), "Model Version 1"),
            new(new AIModelRef(Provider.Id, "model-v2"), "Model Version 2")
        };
        return Task.FromResult<IReadOnlyList<AIModelDescriptor>>(models);
    }
}
```

{% endcode %}

## Declaring PDF Support

{% hint style="info" %}
Declaring PDF support is available from Umbraco.AI 17.11.0.
{% endhint %}

A user can attach a PDF in chat. Umbraco.AI sends the PDF to the model as a file when the model reads PDFs. Otherwise, it sends the text of the PDF.

Declare which models read PDFs by overriding `GetInputSupport` on your capability. Return an `AIModelInputSupport` with `Pdf` set.

{% code title="MyChatCapability.cs" %}

```csharp
using Umbraco.AI.Core.Models;

public override AIModelInputSupport GetInputSupport(string modelId)
    => new() { Pdf = modelId.StartsWith("my-vision-", StringComparison.Ordinal) };
```

{% endcode %}

The `Pdf` value has three states:

| Value   | Meaning                                              | Result in chat                 |
| ------- | ---------------------------------------------------- | ------------------------------ |
| `true`  | The model reads PDFs                                 | The PDF goes to the model      |
| `false` | The model does not read PDFs                         | The text of the PDF goes       |
| `null`  | The capability does not say (the default)            | The text of the PDF goes       |

Umbraco.AI projects the declaration into the model's metadata as `input.pdf` (`AIModelMetadataKeys.InputPdf`). The method must be cheap, local and synchronous. It runs on every request, so it can't depend on the model list.

Extracted PDF text in chat is cut at 100,000 characters. A PDF with no text layer sends `[File: <name>]` and the line "No text could be read from this PDF."

## Implementing IChatClient

The `IChatClient` interface from Microsoft.Extensions.AI:

{% code title="IChatClient.cs" %}

```csharp
public interface IChatClient : IDisposable
{
    ChatClientMetadata Metadata { get; }

    Task<ChatResponse> GetResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        CancellationToken cancellationToken = default);

    IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        CancellationToken cancellationToken = default);

    object? GetService(Type serviceType, object? serviceKey = null);
}
```

{% endcode %}

## Complete IChatClient Example

{% code title="MyChatClient.cs" %}

```csharp
using System.Net.Http.Json;
using System.Runtime.CompilerServices;
using System.Text.Json;
using Microsoft.Extensions.AI;

public class MyChatClient : IChatClient
{
    private readonly HttpClient _httpClient;
    private readonly string _modelId;

    public MyChatClient(MyProviderSettings settings, string modelId)
    {
        _modelId = modelId;
        _httpClient = new HttpClient
        {
            BaseAddress = new Uri(settings.BaseUrl ?? "https://api.myprovider.com")
        };
        _httpClient.DefaultRequestHeaders.Add("Authorization", $"Bearer {settings.ApiKey}");
    }

    public ChatClientMetadata Metadata => new(
        providerName: "MyProvider",
        providerUri: new Uri("https://myprovider.com"),
        defaultModelId: _modelId);

    public async Task<ChatResponse> GetResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        CancellationToken cancellationToken = default)
    {
        var request = BuildRequest(messages, options, stream: false);

        var response = await _httpClient.PostAsJsonAsync(
            "/v1/chat/completions",
            request,
            cancellationToken);

        response.EnsureSuccessStatusCode();

        var result = await response.Content.ReadFromJsonAsync<ApiResponse>(
            cancellationToken: cancellationToken);

        return new ChatResponse(
            new ChatMessage(ChatRole.Assistant, result!.Choices[0].Message.Content))
        {
            ModelId = result.Model,
            FinishReason = MapFinishReason(result.Choices[0].FinishReason),
            Usage = new UsageDetails
            {
                InputTokenCount = result.Usage.PromptTokens,
                OutputTokenCount = result.Usage.CompletionTokens,
                TotalTokenCount = result.Usage.TotalTokens
            }
        };
    }

    public async IAsyncEnumerable<ChatResponseUpdate> GetStreamingResponseAsync(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options = null,
        [EnumeratorCancellation] CancellationToken cancellationToken = default)
    {
        var request = BuildRequest(messages, options, stream: true);

        using var httpRequest = new HttpRequestMessage(HttpMethod.Post, "/v1/chat/completions")
        {
            Content = JsonContent.Create(request)
        };

        using var response = await _httpClient.SendAsync(
            httpRequest,
            HttpCompletionOption.ResponseHeadersRead,
            cancellationToken);

        response.EnsureSuccessStatusCode();

        await using var stream = await response.Content.ReadAsStreamAsync(cancellationToken);
        using var reader = new StreamReader(stream);

        while (!reader.EndOfStream)
        {
            var line = await reader.ReadLineAsync(cancellationToken);

            if (string.IsNullOrEmpty(line) || !line.StartsWith("data: "))
                continue;

            var data = line[6..];
            if (data == "[DONE]")
                yield break;

            var chunk = JsonSerializer.Deserialize<StreamChunk>(data);
            if (chunk?.Choices[0].Delta.Content is { } content)
            {
                yield return new ChatResponseUpdate(ChatRole.Assistant, content);
            }

            if (chunk?.Choices[0].FinishReason is { } reason)
            {
                yield return new ChatResponseUpdate
                {
                    FinishReason = MapFinishReason(reason)
                };
            }
        }
    }

    public object? GetService(Type serviceType, object? serviceKey = null) => null;

    public void Dispose() => _httpClient.Dispose();

    private object BuildRequest(
        IEnumerable<ChatMessage> messages,
        ChatOptions? options,
        bool stream)
    {
        return new
        {
            model = _modelId,
            messages = messages.Select(m => new
            {
                role = m.Role.Value,
                content = m.Text
            }),
            temperature = options?.Temperature,
            max_tokens = options?.MaxOutputTokens,
            stream
        };
    }

    private static ChatFinishReason? MapFinishReason(string? reason) => reason switch
    {
        "stop" => ChatFinishReason.Stop,
        "length" => ChatFinishReason.Length,
        "content_filter" => ChatFinishReason.ContentFilter,
        _ => null
    };
}

// API response models
internal class ApiResponse
{
    public string Model { get; set; } = "";
    public List<Choice> Choices { get; set; } = new();
    public Usage Usage { get; set; } = new();
}

internal class Choice
{
    public MessageContent Message { get; set; } = new();
    public string? FinishReason { get; set; }
}

internal class MessageContent
{
    public string Content { get; set; } = "";
}

internal class Usage
{
    public int PromptTokens { get; set; }
    public int CompletionTokens { get; set; }
    public int TotalTokens { get; set; }
}

internal class StreamChunk
{
    public List<StreamChoice> Choices { get; set; } = new();
}

internal class StreamChoice
{
    public DeltaContent Delta { get; set; } = new();
    public string? FinishReason { get; set; }
}

internal class DeltaContent
{
    public string? Content { get; set; }
}
```

{% endcode %}

## Using Existing `M.E.AI` Clients

If your AI service already has a Microsoft.Extensions.AI (`M.E.AI`) client, use it directly:

{% code title="MyOpenAICompatibleCapability.cs" %}

```csharp
using System.ClientModel;
using Microsoft.Extensions.AI;
using OpenAI;
using Umbraco.AI.Core.Models;
using Umbraco.AI.Core.Providers;

public class MyOpenAICompatibleCapability : AIChatCapabilityBase<MyProviderSettings>
{
    public MyOpenAICompatibleCapability(IAIProvider provider) : base(provider) { }

    protected override IChatClient CreateClient(MyProviderSettings settings, string? modelId)
    {
        // Use the OpenAI client with a custom endpoint
        var client = new OpenAIClient(new ApiKeyCredential(settings.ApiKey!), new OpenAIClientOptions
        {
            Endpoint = new Uri(settings.BaseUrl!)
        });

        return client.GetChatClient(modelId ?? "gpt-4o").AsIChatClient();
    }

    protected override Task<IReadOnlyList<AIModelDescriptor>> GetModelsAsync(
        MyProviderSettings settings,
        CancellationToken cancellationToken = default)
    {
        // Return models available through your service
        return Task.FromResult<IReadOnlyList<AIModelDescriptor>>(new List<AIModelDescriptor>
        {
            new(new AIModelRef(Provider.Id, "gpt-4o"), "GPT-4o"),
            new(new AIModelRef(Provider.Id, "gpt-4o-mini"), "GPT-4o Mini")
        });
    }
}
```

{% endcode %}

## Handling ChatOptions

Profile settings and request options are merged into `ChatOptions`:

{% code title="MyChatClient.cs" %}

```csharp
protected override IChatClient CreateClient(MyProviderSettings settings, string? modelId)
{
    // The client receives ChatOptions in GetResponseAsync
    // Profile settings (temperature, max tokens) are passed through options
    return new MyChatClient(settings, modelId);
}

// In your client:
public async Task<ChatResponse> GetResponseAsync(
    IEnumerable<ChatMessage> messages,
    ChatOptions? options = null,
    CancellationToken cancellationToken = default)
{
    var request = new
    {
        model = _modelId,
        messages = messages.Select(m => new { role = m.Role.Value, content = m.Text }),
        temperature = options?.Temperature,      // From profile or request
        max_tokens = options?.MaxOutputTokens,   // From profile or request
        stop = options?.StopSequences?.ToArray()
    };

    // Send request...
}
```

{% endcode %}
