---
description: >-
    Ask typed yes/no, pick-one, and score questions using the experimental Decision API.
---

# Decision

{% hint style="warning" %}
Decision is **experimental**. The API surface may change between releases. It is disabled by default. See [Enabling Decision](#enabling-decision) below.
{% endhint %}

{% hint style="info" %}

From Umbraco.AI 17.11.0, Decision uses the Microsoft.Extensions.AI Decision types. The change breaks code written against the earlier experimental API.

`IAIDecisionClient` and the `AIDecision*` request, response, question, answer, and option types are removed. `IAIDecisionService`, Decision middleware, and Decision capabilities now take and return the Microsoft.Extensions.AI types. For example, `AskAsync` is replaced by `GetDecisionAsync`. The Management API Decision models changed to match.

{% endhint %}

The Decision API asks a model typed questions about a piece of content and returns typed answers. You do not prompt a chat model and parse its text. Instead, you describe what to decide and get back the probability of "yes", the key of one option, or a score. Pick-one and score answers also include a probability for every option or level.

Use Decision for classification-shaped tasks, such as:

- Checking whether a comment is spam
- Routing a request to the right team or agent
- Rating the quality or tone of a piece of content

Decision is built on the Microsoft.Extensions.AI `IDecisionClient`. Its request, question, and answer types are Microsoft.Extensions.AI types. Umbraco AI adds profiles, connections, notifications, telemetry, and usage tracking on top.

## Enabling Decision

Decision is gated behind a feature flag. Until you enable it:

- The capability is hidden from discovery and is **not selectable** in the profile editor.
- Profiles using the capability cannot be created.
- The **Default Decision Profile** setting is hidden.
- Providers that only support Decision, such as [TypeSafe AI](../../providers/typesafe.md), are not listed.
- The Management API endpoint returns **404**.

Enable the flag in `appsettings.json`:

{% code title="appsettings.json" %}

```json
{
    "Umbraco": {
        "AI": {
            "Experimental": {
                "Decision": true
            }
        }
    }
}
```

{% endcode %}

Restart the site after changing the flag.

The Umbraco AI C# API is marked with `[Experimental("UMBRACOAI_DECISION")]`. The Microsoft.Extensions.AI Decision types are marked with `[Experimental("MEAI001")]`. The compiler reports an error when you use either until you suppress its diagnostic. Suppress both in each file that calls the API:

{% code title="C#" %}

```csharp
#pragma warning disable UMBRACOAI_DECISION
#pragma warning disable MEAI001
```

{% endcode %}

The diagnostics and the feature flag are independent. The diagnostics only let your code compile against the API. The flag controls whether the capability is available at runtime.

## Requests, Questions, and Answers

A Decision call is a `DecisionRequest`. It is made up of:

- **State**: the content being judged, such as a comment or a page body, as a JSON value. It is optional, and every question in the call shares it.
- **Contents**: optional extra content, such as images, that every question shares. See [Images](#images).
- **Questions**: one or more typed questions about the state. The questions can be of different kinds.

The response is a `DecisionResponse`. It holds one typed answer per question, in the order you asked them, plus the model and token usage for the whole call.

Each kind of question has its own Microsoft.Extensions.AI class and its own answer class:

| Question | Answer | Answers with | Guide |
| --- | --- | --- | --- |
| `BinaryDecisionQuestion` | `BinaryDecisionAnswer` | The probability that the answer is "yes" | [Yes/No Questions](binary.md) |
| `ChoiceDecisionQuestion` | `ChoiceDecisionAnswer` | The ID of one of 2 to 255 candidates | [Pick-One Questions](choice.md) |
| `ScoreDecisionQuestion` | `ScoreDecisionAnswer` | A score against 2 to 10 labelled levels | [Score Questions](score.md) |

Every question has an `Id` that you choose, and instructions that say what to decide. The `Id` must not be blank, and must be unique within the request. Look up an answer with `response.GetAnswer(id)`.

`DecisionResponse` has these properties:

| Property | Type | Description |
| --- | --- | --- |
| `Answers` | `IList<DecisionAnswer>` | One answer per question, in question order. |
| `ModelId` | `string?` | The model that produced the answers, when known. |
| `Usage` | `UsageDetails?` | Token usage for the whole call, when the provider reports it. |
| `RawRepresentation` | `object?` | The provider's own response object, when the provider exposes one. |

Every answer has a `QuestionId` and a `Kind`. It also has an `AdditionalProperties` dictionary. A provider that reports its own confidence in an answer stores it under the `confidence` key, as a number from 0.0 to 1.0. The `AIDecisionAnswerProperties.Confidence` constant holds that key. Confidence values from different providers are not comparable.

### Unanswered questions

A model can decline to answer a question, for example because it refuses. The answer for that question is then an `UnansweredDecisionAnswer`, with a `Reason`, instead of the kind of answer you asked for. An unanswered question is not "no" and is not a low score. Check for it before you read an answer:

{% code title="Unanswered check" %}

```csharp
if (response.GetAnswer("spam") is UnansweredDecisionAnswer unanswered)
{
    // unanswered.Reason says why, and unanswered.Kind is the kind of question
}
```

{% endcode %}

Other parts of Umbraco AI handle an unanswered question as follows:

- The Automate single-question Decision actions fail the step with a validation error. See [Decision Actions](../../../umbraco-automate/add-ons/ai/actions.md#decision-actions).
- The Decision Safety Judge guardrail evaluator treats it as an evaluator error, so the rule's existing error handling applies. The Decision Judge test grader reports an error result, not a fail.
- Agent routing in Auto mode and the Copilot memory save check treat it as no opinion, and hand over to the next selector or check.

## IAIDecisionService

`IAIDecisionService` is the primary interface for asking questions. It lives in the `Umbraco.AI.Core.Decision` namespace and mirrors `IAIChatService`. It takes a builder, which carries the profile, the alias, and any per-call options. It has two methods:

- `GetDecisionAsync` answers a `DecisionRequest` and returns the `DecisionResponse`. It publishes notifications and records the call for auditing and telemetry.
- `CreateDecisionClientAsync` returns a Microsoft.Extensions.AI `IDecisionClient` for a profile. Use it with Microsoft.Extensions.AI's typed `DecisionDefinition<T>`. See [Typed Results](#typed-results).

{% code title="IAIDecisionService.cs" %}

```csharp
[Experimental("UMBRACOAI_DECISION")]
public interface IAIDecisionService
{
    Task<DecisionResponse> GetDecisionAsync(
        Action<AIDecisionBuilder> configure,
        DecisionRequest request,
        CancellationToken cancellationToken = default);

    Task<IDecisionClient> CreateDecisionClientAsync(
        Action<AIDecisionBuilder> configure,
        CancellationToken cancellationToken = default);
}
```

{% endcode %}

Calling the client that `CreateDecisionClientAsync` returns does not publish the Decision executing and executed notifications. Use `GetDecisionAsync` when you need them.

## Basic Usage

The following example checks whether a comment is spam, using the default Decision profile. The comment is passed as the state:

{% code title="SpamChecker.cs" %}

```csharp
#pragma warning disable UMBRACOAI_DECISION
#pragma warning disable MEAI001

using System.Text.Json;
using Microsoft.Extensions.AI;
using Umbraco.AI.Core.Decision;

namespace MyProject.Services;

public class SpamChecker
{
    private readonly IAIDecisionService _decisionService;

    public SpamChecker(IAIDecisionService decisionService)
    {
        _decisionService = decisionService;
    }

    public async Task<bool> IsSpamAsync(string comment, CancellationToken cancellationToken)
    {
        var request = new DecisionRequest([new BinaryDecisionQuestion("spam", "Is this comment spam?")])
        {
            State = JsonSerializer.SerializeToElement(comment)
        };

        DecisionResponse response = await _decisionService.GetDecisionAsync(
            decision => decision.WithAlias("spam-check"),
            request,
            cancellationToken);

        // An unanswered question is not "no". Here it counts as not spam.
        return response.GetAnswer("spam") is BinaryDecisionAnswer answer && answer.TrueProbability >= 0.5;
    }
}
```

{% endcode %}

`WithAlias` is required. The alias identifies the call in auditing and telemetry. When you do not name a profile, the call uses the default Decision profile.

The answer holds a probability. You choose the threshold that counts as "yes". This example uses 0.5.

## Asking Multiple Questions at Once

Add more questions to the request to ask them about the same state. All the questions are answered in a single model call, and the call is recorded as one usage entry. The questions can be of different kinds.

Each answer is returned under its question's `Id`. Match it to the answer class for that kind of question.

{% code title="CommentTriage.cs" %}

```csharp
#pragma warning disable UMBRACOAI_DECISION
#pragma warning disable MEAI001

using System.Text.Json;
using Microsoft.Extensions.AI;
using Umbraco.AI.Core.Decision;

namespace MyProject.Services;

public class CommentTriage
{
    private readonly IAIDecisionService _decisionService;

    public CommentTriage(IAIDecisionService decisionService)
    {
        _decisionService = decisionService;
    }

    public async Task TriageAsync(string comment, CancellationToken cancellationToken)
    {
        var request = new DecisionRequest(
        [
            new BinaryDecisionQuestion("spam", "Is this comment spam?"),
            new ChoiceDecisionQuestion(
                "topic",
                [
                    new DecisionCandidate("product", "The product itself"),
                    new DecisionCandidate("delivery", "Shipping and delivery"),
                    new DecisionCandidate("other", "Anything else")
                ],
                "What is this comment about?"),
            new ScoreDecisionQuestion(
                "tone",
                [
                    new DecisionScoreLevel("negative", "Unhappy or critical"),
                    new DecisionScoreLevel("neutral", "Factual, no strong feeling"),
                    new DecisionScoreLevel("positive", "Happy or complimentary")
                ],
                "How positive is the tone of this comment?")
        ])
        {
            State = JsonSerializer.SerializeToElement(comment)
        };

        DecisionResponse response = await _decisionService.GetDecisionAsync(
            decision => decision.WithAlias("comment-triage"),
            request,
            cancellationToken);

        if (response.GetAnswer("spam") is BinaryDecisionAnswer spam)
        {
            bool isSpam = spam.TrueProbability >= 0.5;
        }

        if (response.GetAnswer("topic") is ChoiceDecisionAnswer topic)
        {
            string topicId = topic.SelectedCandidateId;
        }

        if (response.GetAnswer("tone") is ScoreDecisionAnswer tone)
        {
            double? toneScore = tone.Score;
        }
    }
}
```

{% endcode %}

Batched questions are available from C# only. The [Management API](../../management-api/decision/README.md) and the [Decision Controller](../../frontend/decision-controller.md) ask one question per call. In Umbraco Automate, the **Ask Questions** action asks multiple questions in one call.

## Typed Results

Microsoft.Extensions.AI can bind answers to a result class of your own. Declare the questions with a `DecisionDefinition<T>`, and call it on the client from `CreateDecisionClientAsync`. The `GetDecisionAsync` extension method takes the state as a value and serializes it for you:

{% code title="TypedSpamChecker.cs" %}

```csharp
#pragma warning disable UMBRACOAI_DECISION
#pragma warning disable MEAI001

using Microsoft.Extensions.AI;
using Umbraco.AI.Core.Decision;

namespace MyProject.Services;

public sealed class SpamVerdict
{
    public double SpamProbability { get; set; }
}

public class TypedSpamChecker
{
    private static readonly DecisionDefinition<SpamVerdict> Definition = DecisionDefinition<SpamVerdict>.Create(
        decision => decision.BinaryProbability(verdict => verdict.SpamProbability, "Is this comment spam?"));

    private readonly IAIDecisionService _decisionService;

    public TypedSpamChecker(IAIDecisionService decisionService)
    {
        _decisionService = decisionService;
    }

    public async Task<double> GetSpamProbabilityAsync(string comment, CancellationToken cancellationToken)
    {
        IDecisionClient client = await _decisionService.CreateDecisionClientAsync(
            decision => decision.WithAlias("typed-spam-check"),
            cancellationToken);

        DecisionResponse<SpamVerdict> response = await client.GetDecisionAsync(
            comment,
            Definition,
            cancellationToken: cancellationToken);

        return response.Result.SpamProbability;
    }
}
```

{% endcode %}

If a question that the result needs comes back unanswered, Microsoft.Extensions.AI throws a `DecisionUnansweredException`. Its `Response` property holds the full response.

## Choosing a Profile

When you do not name a profile, the service uses the default Decision profile. Set it under the **AI** section > **Settings**, or with the `DefaultDecisionProfileAlias` fallback in [`AIOptions`](../../reference/configuration/ai-options.md).

To use a specific profile, call `WithProfile` on the builder with its alias or ID. To override the profile's model for one call, call `WithDecisionOptions`:

{% code title="ProfileSelection.cs" %}

```csharp
#pragma warning disable UMBRACOAI_DECISION
#pragma warning disable MEAI001

using Microsoft.Extensions.AI;
using Umbraco.AI.Core.Decision;

namespace MyProject.Services;

public class ProfileSelection
{
    private readonly IAIDecisionService _decisionService;

    public ProfileSelection(IAIDecisionService decisionService)
    {
        _decisionService = decisionService;
    }

    public async Task AskAsync(Guid profileId, DecisionRequest request, CancellationToken cancellationToken)
    {
        // Default Decision profile
        await _decisionService.GetDecisionAsync(
            decision => decision.WithAlias("phone-check"), request, cancellationToken);

        // Profile by alias
        await _decisionService.GetDecisionAsync(
            decision => decision.WithAlias("phone-check").WithProfile("moderation"), request, cancellationToken);

        // Profile by ID
        await _decisionService.GetDecisionAsync(
            decision => decision.WithAlias("phone-check").WithProfile(profileId), request, cancellationToken);

        // Model override for one call
        await _decisionService.GetDecisionAsync(
            decision => decision
                .WithAlias("phone-check")
                .WithProfile("moderation")
                .WithDecisionOptions(new DecisionOptions { ModelId = "jev-latest" }),
            request,
            cancellationToken);
    }
}
```

{% endcode %}

## Images

Put images on the request's `Contents`, as `DataContent` items. Every question in the request sees them.

{% code title="ImageCheck.cs" %}

```csharp
#pragma warning disable UMBRACOAI_DECISION
#pragma warning disable MEAI001

using Microsoft.Extensions.AI;
using Umbraco.AI.Core.Decision;

namespace MyProject.Services;

public class ImageCheck
{
    private readonly IAIDecisionService _decisionService;

    public ImageCheck(IAIDecisionService decisionService)
    {
        _decisionService = decisionService;
    }

    public async Task<bool> ShowsAPersonAsync(byte[] png, CancellationToken cancellationToken)
    {
        var request = new DecisionRequest([new BinaryDecisionQuestion("person", "Does the image show a person?")])
        {
            Contents = [new DataContent(png, "image/png") { Name = "photo.png" }]
        };

        DecisionResponse response = await _decisionService.GetDecisionAsync(
            decision => decision.WithAlias("image-check").WithProfile("vision"),
            request,
            cancellationToken);

        return response.GetAnswer("person") is BinaryDecisionAnswer answer && answer.TrueProbability >= 0.5;
    }
}
```

{% endcode %}

A provider that cannot take images fails the call with an `AIProviderException` in the `InvalidRequest` category. The message names the problem. [TypeSafe AI](../../providers/typesafe.md) takes text only, so use a profile on a provider that takes images, such as [OpenAI](../../providers/openai.md).

The audit and usage entries for a request with images list each item's media type, name, and size. They never store the image data.

## AIDecisionBuilder

The builder configures auditing, telemetry, the profile, and per-call options. Both `GetDecisionAsync` and `CreateDecisionClientAsync` take one.

| Method | Description |
| --- | --- |
| `.WithAlias(string alias)` | Sets an alias for auditing and telemetry. **Required.** The same alias always produces the same inline decision ID. |
| `.WithName(string name)` | Sets a display name. Defaults to the alias. |
| `.WithProfile(Guid profileId)` | Selects a profile by ID. Uses the default Decision profile if omitted. |
| `.WithProfile(string profileAlias)` | Selects a profile by alias. |
| `.WithDecisionOptions(DecisionOptions options)` | Sets per-call options, such as a model override. |
| `.WithContextItems(IEnumerable<AIRequestContextItem> items)` | Attaches context items to the request. |
| `.AsPassThrough()` | Skips notifications and duration tracking when a parent feature already handles them. |

## Errors

The service checks the request before it contacts any provider. It also checks the provider's answers before it returns them.

| Exception | When |
| --- | --- |
| `ArgumentException` | The request is invalid. For example, it has no questions, or a question `Id` is blank or used twice. Also thrown when the instructions are empty. A choice question needs 2 to 255 candidates. A score question needs 2 to 10 levels. Candidate and level IDs must be unique and not blank. Level descriptions must not be blank. |
| `InvalidOperationException` | Decision is turned off. Also thrown when no profile has the given ID or alias, the profile is not a Decision profile, or no default Decision profile exists. Also thrown when the builder has no alias, or a notification handler cancels the call. |
| `AIProviderException` | The provider call failed, for example because of an invalid API key or rate limiting. Also thrown when the provider's answers do not match the questions. For example, an answer is missing, out of order, or of the wrong kind. Another example is probabilities that do not add up to 1. The call is recorded as failed. |

An unanswered question is not an exception. It comes back as an `UnansweredDecisionAnswer`.

## Setting Up Decision

### 1. Enable the Feature Flag

See [Enabling Decision](#enabling-decision) above.

### 2. Install a Provider with Decision Support

Two providers have Decision support:

- [TypeSafe AI](../../providers/typesafe.md) takes text only.
- [OpenAI](../../providers/openai.md) takes text and images. Its Decision models are the `gpt-6-luna` models that your account lists.

{% code title="Terminal" %}

```bash
dotnet add package Umbraco.AI.TypeSafe
```

{% endcode %}

### 3. Create a Connection and Profile

Create a connection for the provider in the backoffice. Then create a profile with the **Decision** capability and one of the provider's models, such as `jev-latest` for TypeSafe AI. Decision profiles have no extra settings.

### 4. Set the Default Decision Profile

Go to the **AI** section > **Settings** and pick the profile under **Default Decision Profile**. Calls that do not name a profile use it.

## Decision in Guardrails and Tests

Once Decision is enabled, you can also use it without writing code:

- The **Decision Safety Judge** guardrail evaluator flags content that a Decision profile judges unsafe. See [Decision Safety Judge Evaluator](../../backoffice/managing-guardrails.md#decision-safety-judge-evaluator).
- The **Decision Judge** test grader passes test output that a Decision profile judges to meet your criteria. See [decision-judge](../../testing-and-evaluation/graders.md#decision-judge).

Both are only listed while the feature flag is on. They do not fall back to the LLM judges. If Decision is unavailable, they fail safe with a reason. If the model does not answer, the guardrail evaluator reports an evaluator error, and the test grader reports an error result instead of a fail.

## In This Section

{% content-ref url="binary.md" %}
[Yes/No Questions](binary.md)
{% endcontent-ref %}

{% content-ref url="choice.md" %}
[Pick-One Questions](choice.md)
{% endcontent-ref %}

{% content-ref url="score.md" %}
[Score Questions](score.md)
{% endcontent-ref %}

## Related

- [Capabilities](../../concepts/capabilities.md) - Available capability types
- [TypeSafe AI Provider](../../providers/typesafe.md) - Provider with Decision support
- [OpenAI Provider](../../providers/openai.md) - Provider with Decision support, including images
- [Decision Controller](../../frontend/decision-controller.md) - Frontend API
- [Decision Management API](../../management-api/decision/README.md) - REST endpoint
- [Decision Capability](../../extending/providers/decision-capability.md) - Add Decision to a custom provider
- [Managing Guardrails](../../backoffice/managing-guardrails.md) - Decision Safety Judge evaluator
- [Graders](../../testing-and-evaluation/graders.md) - Decision Judge test grader
