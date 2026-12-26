---
description: >-
    Implement the experimental Decision capability for your custom provider.
---

# Decision Capability

{% hint style="warning" %}
Decision is **experimental**. When the `Umbraco:AI:Experimental:Decision` feature flag is off, the capability is hidden from discovery and not selectable in the profile editor, even if a provider implements it. A provider whose only capability is Decision is not listed at all while the flag is off.
{% endhint %}

The Decision capability answers typed yes/no, pick-one, and score questions. Implement it by extending `AIDecisionCapabilityBase<TSettings>` and returning a Microsoft.Extensions.AI `IDecisionClient`.

Your provider maps the Microsoft.Extensions.AI `DecisionRequest` to its service and builds the `DecisionResponse` itself. If your service has a Microsoft.Extensions.AI decision adapter, return that client directly. The [OpenAI provider](../../providers/openai.md) does this.

{% hint style="info" %}
Umbraco AI's C# Decision API is marked `[Experimental("UMBRACOAI_DECISION")]`, and the Microsoft.Extensions.AI Decision types are marked `[Experimental("MEAI001")]`. Add `#pragma warning disable UMBRACOAI_DECISION` and `#pragma warning disable MEAI001` to each file that implements or uses them.
{% endhint %}

## Base Class

{% code title="AIDecisionCapabilityBase<TSettings>" %}

```csharp
[Experimental("UMBRACOAI_DECISION")]
public abstract class AIDecisionCapabilityBase<TSettings>(IAIProvider provider)
    : AICapabilityBase<TSettings>(provider), IAICapability<TSettings>, IAIDecisionCapability
    where TSettings : class
{
    public override AICapability Kind => AICapability.Decision;

    // Override this (or CreateClientAsync) to create an IDecisionClient
    protected virtual IDecisionClient CreateClient(TSettings settings, string? modelId) { /* ... */ }

    // Override this for an async variant
    protected virtual Task<IDecisionClient> CreateClientAsync(
        TSettings settings, string? modelId, CancellationToken cancellationToken = default) { /* ... */ }

    // Inherited from AICapabilityBase<TSettings>: return available models
    protected abstract Task<IReadOnlyList<AIModelDescriptor>> GetModelsAsync(
        TSettings settings,
        CancellationToken cancellationToken = default);
}
```

{% endcode %}

A settings-free `AIDecisionCapabilityBase` also exists for providers without connection settings. `AIDecisionCapabilityBase<TSettings, TCapabilitySettings>` adds per-profile capability settings, applied to each request's `DecisionOptions` through `ApplyCapabilitySettings`.

## The IDecisionClient Contract

{% code title="IDecisionClient" %}

```csharp
public interface IDecisionClient : IDisposable
{
    Task<DecisionResponse> GetDecisionAsync(
        DecisionRequest request,
        DecisionOptions? options = null,
        CancellationToken cancellationToken = default);

    object? GetService(Type serviceType, object? serviceKey = null);
}
```

{% endcode %}

Each call receives one `DecisionRequest`:

- `State` is the content being judged, as a JSON value. It can be `null`, and every question shares it.
- `Contents` holds optional extra content, such as images. Every question shares it.
- `Questions` holds one or more questions. Each has a unique, non-blank `Id`. The questions can be of different kinds.

Your client answers every question and returns the answers in `DecisionResponse.Answers`, in question order. Answer all the questions in a single call to your service when it supports that.

Your client must follow these rules:

- **Return one answer per question, in question order, of the matching kind.** Answer a `BinaryDecisionQuestion` with a `BinaryDecisionAnswer`, a `ChoiceDecisionQuestion` with a `ChoiceDecisionAnswer`, and a `ScoreDecisionQuestion` with a `ScoreDecisionAnswer`. Give each answer its question's `Id` as the `QuestionId`.
- **Return an `UnansweredDecisionAnswer` when the model declines a question.** Use the question's `Id` and `Kind`, and set a `Reason`. An unanswered answer passes the checks below without further validation. Callers treat it differently from a low score or a "no".
- **Return complete probabilities.** A choice answer needs a probability for every candidate ID, and a score answer needs one for every level ID. If your service leaves out candidates or levels with a probability of zero, add them with `0`.
- **Use the caller's model when set.** Prefer `options?.ModelId` over the model the client was created with.
- **Throw `NotSupportedException` for content you cannot take.** If your service cannot take images in `Contents`, throw it with a message that names the problem. Umbraco AI reports it as an `AIProviderException` in the `InvalidRequest` category.
- **Throw on other failures.** Let HTTP errors surface as exceptions, such as `HttpRequestException` with a `StatusCode`. Umbraco AI classifies them through your provider's error classifier.
- **Do not validate the request shape.** Umbraco AI checks question IDs, instructions, candidate counts, and level counts before your client is called.

Umbraco AI wraps your client with validation, error classification, middleware, telemetry, and usage tracking. It also checks your answers, and reports an `AIProviderException` when it finds any of these:

- A missing, extra, or reordered answer, or an answer of the wrong kind.
- A probability outside 0 to 1, or probabilities that do not add up to 1.
- A choice that is not a candidate ID, or a non-null score outside 0 to the number of levels minus 1.
- A confidence outside 0 to 1.

Setting `Usage` on the response makes token counts appear in [Usage Analytics](../../backoffice/usage-analytics.md). One call is recorded as one usage entry, however many questions it holds.

## Answer Types

Create each answer with its constructor, and set `ModelId` and `Usage` once, on the `DecisionResponse`, because they cover the whole call.

| Answer | Constructor arguments | Notes |
| --- | --- | --- |
| `BinaryDecisionAnswer` | `questionId`, `trueProbability` (0.0 to 1.0) | None. |
| `ChoiceDecisionAnswer` | `questionId`, `selectedCandidateId`, `probabilities` (one `DecisionProbability` per candidate) | None. |
| `ScoreDecisionAnswer` | `questionId`, `score` (0-based, fractional position in the levels, or `null`), `probabilities` (one `DecisionProbability` per level) | When `score` is `null`, callers work out the score from the probabilities. |
| `UnansweredDecisionAnswer` | `questionId`, `kind` | Set `Reason`. |

Every answer also has a `RawRepresentation` and an `AdditionalProperties` dictionary. If your service reports a confidence in a choice or score answer, set `AdditionalProperties["confidence"]` to a `double` from 0.0 to 1.0. The `AIDecisionAnswerProperties.Confidence` constant holds that key. A binary answer has no confidence value.

## Basic Implementation

{% code title="MyDecisionCapability.cs" %}

```csharp
#pragma warning disable UMBRACOAI_DECISION
#pragma warning disable MEAI001

using Microsoft.Extensions.AI;
using Umbraco.AI.Core.Decision;
using Umbraco.AI.Core.Models;
using Umbraco.AI.Core.Providers;

namespace MyProvider;

public class MyDecisionCapability : AIDecisionCapabilityBase<MyProviderSettings>
{
    public MyDecisionCapability(IAIProvider provider) : base(provider) { }

    protected override IDecisionClient CreateClient(MyProviderSettings settings, string? modelId)
    {
        return new MyDecisionClient(settings, modelId ?? "my-decision-model");
    }

    protected override Task<IReadOnlyList<AIModelDescriptor>> GetModelsAsync(
        MyProviderSettings settings,
        CancellationToken cancellationToken = default)
    {
        var models = new List<AIModelDescriptor>
        {
            new(new AIModelRef(Provider.Id, "my-decision-model"), "My Decision Model")
        };
        return Task.FromResult<IReadOnlyList<AIModelDescriptor>>(models);
    }
}
```

{% endcode %}

The client below shows the shape of the mapping. `MyApi` stands in for your service's own client, and asks one question at a time. If your service accepts multiple questions in one call, send them all together instead. This client takes text only, so it rejects `Contents`.

{% code title="MyDecisionClient.cs" %}

```csharp
#pragma warning disable UMBRACOAI_DECISION
#pragma warning disable MEAI001

using Microsoft.Extensions.AI;

namespace MyProvider;

public class MyDecisionClient : IDecisionClient
{
    private readonly MyProviderSettings _settings;
    private readonly string _modelId;

    public MyDecisionClient(MyProviderSettings settings, string modelId)
    {
        _settings = settings;
        _modelId = modelId;
    }

    public async Task<DecisionResponse> GetDecisionAsync(
        DecisionRequest request,
        DecisionOptions? options = null,
        CancellationToken cancellationToken = default)
    {
        if (request.Contents is { Count: > 0 })
        {
            throw new NotSupportedException("My provider doesn't accept images, only text.");
        }

        var modelId = options?.ModelId ?? _modelId;
        var state = request.State?.ToString();
        var answers = new List<DecisionAnswer>();

        foreach (var question in request.Questions)
        {
            answers.Add(await AnswerAsync(question, state, modelId, cancellationToken));
        }

        return new DecisionResponse(answers) { ModelId = modelId };
    }

    private async Task<DecisionAnswer> AnswerAsync(
        DecisionQuestion question,
        string? state,
        string modelId,
        CancellationToken cancellationToken)
    {
        var instructions = string.Join("\n", question.Instructions.OfType<TextContent>().Select(t => t.Text));

        switch (question)
        {
            case BinaryDecisionQuestion binary:
            {
                double probability = await MyApi.AskYesNoAsync(
                    _settings, modelId, instructions, state, cancellationToken);

                return new BinaryDecisionAnswer(binary.Id, probability);
            }

            case ChoiceDecisionQuestion choice:
            {
                // Returns the chosen ID and a probability per ID
                (string id, Dictionary<string, double> probabilities) = await MyApi.PickAsync(
                    _settings, modelId, instructions, state,
                    choice.Candidates.Select(c => c.Id).ToList(), cancellationToken);

                // Fill in any candidate the service left out
                foreach (var candidate in choice.Candidates)
                {
                    probabilities.TryAdd(candidate.Id, 0);
                }

                return new ChoiceDecisionAnswer(
                    choice.Id,
                    id,
                    probabilities.Select(p => new DecisionProbability(p.Key, p.Value)).ToList());
            }

            case ScoreDecisionQuestion score:
            {
                // Returns a fractional, 0-based score and a probability per level, in level order
                (double value, double[] levelProbabilities) = await MyApi.ScoreAsync(
                    _settings, modelId, instructions, state,
                    score.Levels.Select(l => l.Id).ToList(), cancellationToken);

                return new ScoreDecisionAnswer(
                    score.Id,
                    value,
                    score.Levels
                        .Select((level, index) => new DecisionProbability(level.Id, levelProbabilities[index]))
                        .ToList());
            }

            default:
                throw new NotSupportedException(
                    $"Unsupported decision question type '{question.GetType().Name}'.");
        }
    }

    public object? GetService(Type serviceType, object? serviceKey = null) => null;

    public void Dispose()
    {
    }
}
```

{% endcode %}

## Register in Provider

Add the Decision capability in your provider constructor:

{% code title="MyProvider.cs" %}

```csharp
#pragma warning disable UMBRACOAI_DECISION

using Umbraco.AI.Core.Providers;

namespace MyProvider;

[AIProvider("myprovider", "My AI Provider")]
public class MyProvider : AIProviderBase<MyProviderSettings>
{
    public MyProvider(IAIProviderInfrastructure infrastructure)
        : base(infrastructure)
    {
        WithCapability<MyDecisionCapability>();  // Add Decision support
    }
}
```

{% endcode %}

## Test Connection

The backoffice **Test Connection** button calls `GetModelsAsync` on your provider's first registered capability. Any exception it throws is treated as a failed test. If your service has no models endpoint, you can send a small, cheap request from `GetModelsAsync` to check the credentials. The [TypeSafe AI provider](../../providers/typesafe.md#test-connection) does this.

## Related

- [Creating a Provider](creating-a-provider.md) - Provider setup
- [Chat Capability](chat-capability.md) - Chat capability implementation
- [Speech-to-Text Capability](speech-to-text-capability.md) - Speech-to-text capability implementation
- [Decision API](../../using-the-api/decision/README.md) - Using the Decision API
