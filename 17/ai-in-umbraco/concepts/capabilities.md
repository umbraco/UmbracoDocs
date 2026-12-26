---
description: Capabilities represent the types of AI operations that providers can support.
---

# Capabilities

A capability represents a type of AI operation. Providers implement capabilities to expose their features, and profiles are configured for a specific capability. Capabilities build on Microsoft.Extensions.AI (M.E.AI) interfaces.

## Available Capabilities

| Capability           | Description                                                                          | M.E.AI Interface                                |
| -------------------- | ------------------------------------------------------------------------------------ | ----------------------------------------------- |
| **Chat**             | Conversational AI, text generation, completions                                      | `IChatClient`                                   |
| **Embedding**        | Vector embeddings for semantic search                                                | `IEmbeddingGenerator<string, Embedding<float>>` |
| **Speech-to-Text**   | Audio transcription and voice input                                                  | `ISpeechToTextClient`                           |
| **Image Generation** | Text-to-image generation and image editing (experimental)                            | `IImageGenerator`                               |
| **Decision**         | Typed yes/no, pick-one, and score answers (experimental)                             | `IDecisionClient`                               |
| **Extraction**       | Typed values such as text, numbers, dates, and lists read out of text (experimental) | None. Uses the Umbraco AI `IAIExtractionClient` |

## Chat Capability

The Chat capability provides conversational AI features:

* Text completion and generation
* Multi-turn conversations
* System prompts and instructions
* Streaming responses
* Tool/function calling

{% code title="Example.cs" %}
```csharp
var messages = new List<ChatMessage>
{
    new(ChatRole.System, "You are a helpful assistant."),
    new(ChatRole.User, "What is Umbraco?")
};

var response = await _chatService.GetChatResponseAsync(
    chat => chat.WithAlias("content-chat"),
    messages);
```
{% endcode %}

## Embedding Capability

The Embedding capability generates vector representations of text:

* Semantic search indexing
* Document similarity
* Clustering and classification
* Retrieval-augmented generation (RAG)

{% code title="Example.cs" %}
```csharp
var embedding = await _embeddingService.GenerateEmbeddingAsync(
    emb => emb.WithAlias("content-embedding"),
    "Umbraco is a content management system");

// embedding.Vector contains the float array
```
{% endcode %}

## Speech-to-Text Capability

The Speech-to-Text capability transcribes audio into text:

* Audio file transcription
* Real-time streaming transcription
* Language detection and hints
* Voice input for Contextual Copilot and Copilot Workspace

{% code title="Example.cs" %}
```csharp
var response = await _sttService.TranscribeAsync(
    stt => stt.WithAlias("voice-notes"),
    audioStream);

// response.Text contains the transcribed text
```
{% endcode %}

## Image Generation Capability

{% hint style="warning" %}
Image Generation is **experimental**. It is hidden unless the `Umbraco:AI:Experimental:ImageGeneration` feature flag is enabled, and the C# API surface carries the `UMBRACOAI_IMAGEGEN` diagnostic, which consumers must suppress. See [Using the Image Generation API](../using-the-api/image-generation/) for how to enable it.
{% endhint %}

The Image Generation capability produces images from text prompts:

* Text-to-image generation
* Maskless image editing (transform supplied images)
* Provider-native masked outpainting via an escape hatch
* Per-model size and capability constraints

{% code title="Example.cs" %}
```csharp
#pragma warning disable UMBRACOAI_IMAGEGEN

var response = await _imageGenerationService.GenerateImagesAsync(
    img => img.WithAlias("hero-banner"),
    "A serene mountain landscape at dawn");

// response.Contents contains the generated image content
```
{% endcode %}

## Decision Capability

{% hint style="warning" %}
Decision is **experimental**. It is hidden unless the `Umbraco:AI:Experimental:Decision` feature flag is enabled. The C# API surface carries the `UMBRACOAI_DECISION` and `MEAI001` diagnostics, which consumers must suppress. See [Decision](../using-the-api/decision/README.md) for how to enable it.
{% endhint %}

The Decision capability answers a typed question instead of returning free text:

* Yes/no questions, answered with a probability
* Pick-one questions, answered with the ID of one of 2 to 255 candidates
* Score questions, answered against 2 to 10 labelled levels

Decision uses the Microsoft.Extensions.AI `IDecisionClient` interface and its request, question, and answer types.

{% code title="Example.cs" %}
```csharp
#pragma warning disable UMBRACOAI_DECISION
#pragma warning disable MEAI001

var request = new DecisionRequest([new BinaryDecisionQuestion("spam", "Is this comment spam?")])
{
    State = JsonSerializer.SerializeToElement(commentText)
};

DecisionResponse response = await _decisionService.GetDecisionAsync(
    decision => decision.WithAlias("spam-check"),
    request);

// TrueProbability is the chance of "yes". The answer is unanswered if the model declined.
bool isSpam = response.GetAnswer("spam") is BinaryDecisionAnswer { TrueProbability: >= 0.5 };
```
{% endcode %}

## Extraction Capability

{% hint style="warning" %}
Extraction is **experimental**. It is hidden unless the `Umbraco:AI:Experimental:Extraction` feature flag is enabled. The C# API surface carries the `UMBRACOAI_EXTRACTION` diagnostic, which consumers must suppress. See [Extraction](../using-the-api/extraction.md) for how to enable it.
{% endhint %}

The Extraction capability reads typed values out of a piece of text instead of returning free text:

* Text, numbers, dates, times, and dates with times
* Durations, in a unit you choose
* Lists of every matching item

A value that is not in the text comes back empty, not guessed. Microsoft.Extensions.AI has no abstraction for this kind of model. Extraction uses the Umbraco AI `IAIExtractionClient` interface instead.

{% code title="Example.cs" %}
```csharp
#pragma warning disable UMBRACOAI_EXTRACTION

var response = await _extractionService.ExtractAsync(
    new AINumberExtractionField { Instructions = "The amount the customer paid", Unit = "DKK" },
    ticketText);

// response.Answer.Value is a decimal, or null when no amount is in the text
decimal? amount = response.Answer.Value;
```
{% endcode %}

## Capability and Profile Relationship

Each profile is configured for exactly one capability. This ensures type safety and appropriate settings:

```
Chat Profile
    ├── Capability: Chat
    ├── Connection: OpenAI Prod
    ├── Model: gpt-4o
    └── Settings: AIChatProfileSettings
            ├── Temperature: 0.7
            ├── MaxTokens: 2000
            └── SystemPrompt: "..."

Embedding Profile
    ├── Capability: Embedding
    ├── Connection: OpenAI Prod
    ├── Model: text-embedding-3-small
    └── Settings: AIEmbeddingProfileSettings

Speech-to-Text Profile
    ├── Capability: Speech-to-Text
    ├── Connection: OpenAI Prod
    ├── Model: whisper-1
    └── Settings: AISpeechToTextProfileSettings

Image Generation Profile
    ├── Capability: ImageGeneration
    ├── Connection: OpenAI Prod
    ├── Model: gpt-image-1
    └── Settings: AIImageGenerationProfileSettings

Decision Profile
    ├── Capability: Decision
    ├── Connection: TypeSafe AI
    ├── Model: jev-latest
    └── Settings: AIDecisionProfileSettings (no settings today)

Extraction Profile
    ├── Capability: Extraction
    ├── Connection: Cloudflare
    ├── Model: @cf/cloudflare/clairic
    └── Settings: AIExtractionProfileSettings (no settings today)
```

## Checking Provider Capabilities

Not all providers support all capabilities. You can check what a provider supports:

{% code title="Example.cs" %}
```csharp
var provider = _registry.GetProvider("openai");

if (provider.HasCapability<IAIChatCapability>())
{
    // Provider supports chat
}

if (provider.HasCapability<IAIEmbeddingCapability>())
{
    // Provider supports embeddings
}

if (provider.HasCapability<IAISpeechToTextCapability>())
{
    // Provider supports speech-to-text
}

if (provider.HasCapability<IAIImageGeneratorCapability>())
{
    // Provider supports image generation
}

if (provider.HasCapability<IAIDecisionCapability>())
{
    // Provider supports decisions (experimental, needs UMBRACOAI_DECISION suppressed)
}

if (provider.HasCapability<IAIExtractionCapability>())
{
    // Provider supports extraction (experimental, needs UMBRACOAI_EXTRACTION suppressed)
}
```
{% endcode %}

Experimental capabilities can be switched off for a whole install. To find the capabilities enabled on the current install, call the `GET /umbraco/ai/management/api/v1/capabilities/enabled` endpoint. See [List Capabilities](../management-api/connections/capabilities.md#list-enabled-capabilities).

## Capability Interfaces

Capabilities are defined by interfaces in `Umbraco.AI.Core`:

{% code title="IAIChatCapability.cs" %}
```csharp
public interface IAIChatCapability : IAICapability
{
    Task<IChatClient> CreateClientAsync(
        object? settings = null,
        string? modelId = null,
        CancellationToken cancellationToken = default);
}
```
{% endcode %}

{% code title="IAIEmbeddingCapability.cs" %}
```csharp
public interface IAIEmbeddingCapability : IAICapability
{
    Task<IEmbeddingGenerator<string, Embedding<float>>> CreateGeneratorAsync(
        object? settings,
        string? modelId = null,
        CancellationToken cancellationToken = default);
}
```
{% endcode %}

{% code title="IAISpeechToTextCapability.cs" %}
```csharp
public interface IAISpeechToTextCapability : IAICapability
{
    Task<ISpeechToTextClient> CreateClientAsync(
        object? settings = null,
        string? modelId = null,
        CancellationToken cancellationToken = default);
}
```
{% endcode %}

{% code title="IAIDecisionCapability.cs" %}
```csharp
[Experimental("UMBRACOAI_DECISION")]
public interface IAIDecisionCapability : IAICapability
{
    Task<IDecisionClient> CreateClientAsync(
        object? settings = null,
        string? modelId = null,
        CancellationToken cancellationToken = default);
}
```
{% endcode %}

{% code title="IAIExtractionCapability.cs" %}
```csharp
[Experimental("UMBRACOAI_EXTRACTION")]
public interface IAIExtractionCapability : IAICapability
{
    Task<IAIExtractionClient> CreateClientAsync(
        object? settings = null,
        string? modelId = null,
        CancellationToken cancellationToken = default);
}
```
{% endcode %}

## Related

* [Providers](providers.md) - Implement capabilities
* [Profiles](profiles.md) - Configure capability-specific settings
* [Chat API](../using-the-api/chat/) - Use the Chat capability
* [Embeddings API](../using-the-api/embeddings/) - Use the Embedding capability
* [Speech-to-Text API](../using-the-api/speech-to-text.md) - Use the Speech-to-Text capability
* [Image Generation API](../using-the-api/image-generation/) - Use the Image Generation capability
* [Decision API](../using-the-api/decision/) - Use the Decision capability (experimental)
* [Extraction API](../using-the-api/extraction.md) - Use the Extraction capability (experimental)
