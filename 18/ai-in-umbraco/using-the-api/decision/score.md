---
description: >-
    Score content against labelled levels with the experimental Decision API.
---

# Score Questions

{% hint style="warning" %}
Decision is experimental and disabled by default. See [Enabling Decision](README.md#enabling-decision).
{% endhint %}

Use `ScoreDecisionQuestion` to rate content against an ordered list of labelled levels. The answer is a `ScoreDecisionAnswer`, which returns a score and a probability for each level.

## Question Properties

Create the question with its constructor:

{% code title="ScoreDecisionQuestion" %}

```csharp
new ScoreDecisionQuestion(
    string id,
    IReadOnlyList<DecisionScoreLevel> levels,
    string? instructions = null)
```

{% endcode %}

| Parameter | Required | Description |
| --- | --- | --- |
| `id` | Yes | Identifies the question, and keys its answer in the response. Must not be blank, and must be unique within the request. |
| `levels` | Yes | The levels, **lowest first**. Between 2 and 10 entries. |
| `instructions` | Yes | What to score. Umbraco AI rejects a question with blank instructions. |

Each level is a `DecisionScoreLevel` with an `Id` and a `Description`:

{% code title="DecisionScoreLevel" %}

```csharp
new DecisionScoreLevel(string id, string description)
```

{% endcode %}

Level IDs must be unique and not blank. Level descriptions must not be blank. The ID is the label that keys the answer's probabilities.

Pass the content to judge as the `State` of the `DecisionRequest`. See [Requests, Questions, and Answers](README.md#requests-questions-and-answers).

## Answer Properties

| Property | Type | Description |
| --- | --- | --- |
| `Score` | `double?` | Where the answer landed, as a 0-based position in `Levels`. The value can be fractional, such as `1.8`. `null` when the provider reports only probabilities. |
| `Probabilities` | `IReadOnlyList<DecisionProbability>` | The estimated probability for every level. Each entry has the level's `Id` and a `Value`. The values add up to 1. |

When `Score` is `null`, call `answer.GetExpectedScore(question)` to work out the score from the probabilities.

Read the provider's own confidence in the score from `answer.AdditionalProperties` under the `confidence` key. The key is missing when the provider does not report one. See [Requests, Questions, and Answers](README.md#requests-questions-and-answers).

Look up the answer with `response.GetAnswer(id)`. The answer can also be an `UnansweredDecisionAnswer`, if the model did not answer. See [Unanswered questions](README.md#unanswered-questions).

The answer does not include a level label. To get one, round the score to the nearest position and look it up in `Levels`. With the levels `poor`, `ok`, and `good`, a score of `1.8` sits between `ok` (1) and `good` (2). The nearest level is `good`.

## Example

The following service rates how readable a page summary is:

{% code title="ReadabilityRater.cs" %}

```csharp
#pragma warning disable UMBRACOAI_DECISION
#pragma warning disable MEAI001

using System.Text.Json;
using Microsoft.Extensions.AI;
using Umbraco.AI.Core.Decision;

namespace MyProject.Services;

public class ReadabilityRater
{
    private readonly IAIDecisionService _decisionService;

    public ReadabilityRater(IAIDecisionService decisionService)
    {
        _decisionService = decisionService;
    }

    public async Task<string?> RateAsync(string summary, CancellationToken cancellationToken)
    {
        var question = new ScoreDecisionQuestion(
            "readability",
            [
                new DecisionScoreLevel("poor", "Hard to follow, even for an expert"),
                new DecisionScoreLevel("ok", "Understandable with some effort"),
                new DecisionScoreLevel("good", "Clear to a general audience")
            ],
            "How easy is this summary to read for a general audience?");

        var request = new DecisionRequest([question])
        {
            State = JsonSerializer.SerializeToElement(summary)
        };

        DecisionResponse response = await _decisionService.GetDecisionAsync(
            decision => decision.WithAlias("readability-rating"),
            request,
            cancellationToken);

        if (response.GetAnswer("readability") is not ScoreDecisionAnswer answer)
        {
            return null;
        }

        // The score is a 0-based position. Without one, work it out from the probabilities.
        double? score = answer.Score ?? answer.GetExpectedScore(question);
        if (score is null)
        {
            return null;
        }

        // Round the score to the nearest level
        var nearest = Math.Clamp((int)Math.Round(score.Value), 0, question.Levels.Count - 1);

        return question.Levels[nearest].Id; // "poor", "ok", or "good"
    }
}
```

{% endcode %}

Use `Score` when you need a finer value than the label, such as for sorting or averaging. Use `Probabilities` to see how the model spread its answer across the levels. For example, the entry with the `Id` `poor` holds the probability of `poor`.

## Related

- [Decision](README.md) - Overview, enabling, and profile selection
- [Yes/No Questions](binary.md)
- [Pick-One Questions](choice.md)
