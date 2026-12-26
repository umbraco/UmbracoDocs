---
description: >-
    Ask a yes/no question with the experimental Decision API and read the probability of "yes".
---

# Yes/No Questions

{% hint style="warning" %}
Decision is experimental and disabled by default. See [Enabling Decision](README.md#enabling-decision).
{% endhint %}

Use `BinaryDecisionQuestion` to ask a question that has a yes or no answer. The answer is a `BinaryDecisionAnswer`, which holds the probability that the answer is "yes". You choose the threshold that counts as "yes".

## Question Properties

Create the question with its constructor:

{% code title="BinaryDecisionQuestion" %}

```csharp
new BinaryDecisionQuestion(
    string id,
    string? instructions = null,
    string? trueDescription = null,
    string? falseDescription = null)
```

{% endcode %}

| Parameter | Required | Description |
| --- | --- | --- |
| `id` | Yes | Identifies the question, and keys its answer in the response. Must not be blank, and must be unique within the request. |
| `instructions` | Yes | The yes/no question to decide. Umbraco AI rejects a question with blank instructions. |
| `trueDescription` | No | What counts as "yes", when the instructions alone are not enough. |
| `falseDescription` | No | What counts as "no", when the instructions alone are not enough. |

Pass the content to judge as the `State` of the `DecisionRequest`. See [Requests, Questions, and Answers](README.md#requests-questions-and-answers).

## Answer Properties

| Member | Type | Description |
| --- | --- | --- |
| `QuestionId` | `string` | The `id` of the question this answer belongs to. |
| `TrueProbability` | `double` | The model's estimated probability that the answer is "yes", from 0.0 to 1.0. |

A binary answer has no separate confidence value. `TrueProbability` already tells you how sure the model is.

Look up the answer with `response.GetAnswer(id)`. The answer can also be an `UnansweredDecisionAnswer`, if the model did not answer. See [Unanswered questions](README.md#unanswered-questions).

## Example

The following service flags comments for review. It spells out what "yes" and "no" mean. It uses a low threshold, so a person also reviews comments the model is unsure about:

{% code title="CommentModeration.cs" %}

```csharp
#pragma warning disable UMBRACOAI_DECISION
#pragma warning disable MEAI001

using System.Text.Json;
using Microsoft.Extensions.AI;
using Umbraco.AI.Core.Decision;

namespace MyProject.Services;

public class CommentModeration
{
    private readonly IAIDecisionService _decisionService;

    public CommentModeration(IAIDecisionService decisionService)
    {
        _decisionService = decisionService;
    }

    public async Task<bool> NeedsReviewAsync(string comment, CancellationToken cancellationToken)
    {
        var question = new BinaryDecisionQuestion(
            "spam",
            "Is this comment spam?",
            trueDescription: "Promotional, a scam, or unrelated links",
            falseDescription: "A genuine comment from a reader");

        var request = new DecisionRequest([question])
        {
            State = JsonSerializer.SerializeToElement(comment)
        };

        DecisionResponse response = await _decisionService.GetDecisionAsync(
            decision => decision.WithAlias("comment-moderation"),
            request,
            cancellationToken);

        return response.GetAnswer("spam") switch
        {
            // Review anything with at least a 30% chance of being spam
            BinaryDecisionAnswer answer => answer.TrueProbability >= 0.3,

            // The model did not answer, so a person decides
            _ => true
        };
    }
}
```

{% endcode %}

Raise the threshold to act only on highly likely answers. For example, `answer.TrueProbability >= 0.9` only treats highly likely spam as spam. Read `TrueProbability` directly when you need the number itself, such as for sorting or logging.

## Related

- [Decision](README.md) - Overview, enabling, and profile selection
- [Pick-One Questions](choice.md)
- [Score Questions](score.md)
