---
description: >-
    Ask the experimental Decision API to pick one of a fixed set of candidates and read the chosen ID.
---

# Pick-One Questions

{% hint style="warning" %}
Decision is experimental and disabled by default. See [Enabling Decision](README.md#enabling-decision).
{% endhint %}

Use `ChoiceDecisionQuestion` to have the model pick one candidate from a fixed list. The answer is a `ChoiceDecisionAnswer`, which returns the ID of the chosen candidate.

## Question Properties

Create the question with its constructor:

{% code title="ChoiceDecisionQuestion" %}

```csharp
new ChoiceDecisionQuestion(
    string id,
    IReadOnlyList<DecisionCandidate> candidates,
    string? instructions = null)
```

{% endcode %}

| Parameter | Required | Description |
| --- | --- | --- |
| `id` | Yes | Identifies the question, and keys its answer in the response. Must not be blank, and must be unique within the request. |
| `candidates` | Yes | The candidates to choose from. Between 2 and 255 entries. |
| `instructions` | Yes | What to decide. Umbraco AI rejects a question with blank instructions. |

Each `DecisionCandidate` has an `Id` and a `Description`:

{% code title="DecisionCandidate" %}

```csharp
new DecisionCandidate(string id, string description)
```

{% endcode %}

- `Id` is the value returned when the candidate is chosen. IDs must be unique and not blank. IDs are compared exactly, including case.
- `Description` explains what the candidate means. It must not be empty, so repeat the ID when the ID is already clear.

Pass the content to judge as the `State` of the `DecisionRequest`. See [Requests, Questions, and Answers](README.md#requests-questions-and-answers).

## Answer Properties

| Property | Type | Description |
| --- | --- | --- |
| `SelectedCandidateId` | `string` | The `Id` of the chosen candidate, exactly as you supplied it. |
| `Probabilities` | `IReadOnlyList<DecisionProbability>` | The estimated probability for every candidate. Each entry has an `Id` and a `Value`. The values add up to 1. |

Read the provider's own confidence in the choice from `answer.AdditionalProperties` under the `confidence` key. The key is missing when the provider does not report one. See [Requests, Questions, and Answers](README.md#requests-questions-and-answers).

Look up the answer with `response.GetAnswer(id)`. The answer can also be an `UnansweredDecisionAnswer`, if the model did not answer. See [Unanswered questions](README.md#unanswered-questions).

## Example

The following service routes a support message to a team:

{% code title="SupportRouter.cs" %}

```csharp
#pragma warning disable UMBRACOAI_DECISION
#pragma warning disable MEAI001

using System.Text.Json;
using Microsoft.Extensions.AI;
using Umbraco.AI.Core.Decision;

namespace MyProject.Services;

public class SupportRouter
{
    private readonly IAIDecisionService _decisionService;

    public SupportRouter(IAIDecisionService decisionService)
    {
        _decisionService = decisionService;
    }

    public async Task<string?> RouteAsync(string message, CancellationToken cancellationToken)
    {
        var question = new ChoiceDecisionQuestion(
            "team",
            [
                new DecisionCandidate("billing", "Invoices, payments, and refunds"),
                new DecisionCandidate("technical", "Errors, bugs, and how-to questions"),
                new DecisionCandidate("sales", "Pricing and new purchases")
            ],
            "Which team should handle this message?");

        var request = new DecisionRequest([question])
        {
            State = JsonSerializer.SerializeToElement(message)
        };

        DecisionResponse response = await _decisionService.GetDecisionAsync(
            decision => decision.WithAlias("support-routing"),
            request,
            cancellationToken);

        return response.GetAnswer("team") is ChoiceDecisionAnswer answer
            ? answer.SelectedCandidateId // "billing", "technical", or "sales"
            : null;
    }
}
```

{% endcode %}

## Related

- [Decision](README.md) - Overview, enabling, and profile selection
- [Yes/No Questions](binary.md)
- [Score Questions](score.md)
