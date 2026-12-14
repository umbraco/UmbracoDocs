---
description: The built-in Engage knowledge set that gives the Copilot background on Engage concepts.
---

# Knowledge Set

Umbraco Engage AI ships a knowledge set named **Umbraco Engage**. It gives the Copilot background on Engage concepts, so an agent can explain what a goal or a segment is.

{% hint style="info" %}
The Engage knowledge set is available from Umbraco Engage AI 17.1.
{% endhint %}

The knowledge set needs no setup. Installing `Umbraco.Engage.AI` adds it, and Umbraco.AI finds it on its own.

## What it covers

The knowledge set has four topics:

| Topic             | Covers                                                                                   |
| ----------------- | ---------------------------------------------------------------------------------------- |
| What is Engage    | What Umbraco Engage does, and how often its reports are rebuilt.                         |
| Goals             | What goals are, macro and micro goals, inverted goals, and how conversions are counted. |
| Segments          | How visitor segments are defined and evaluated.                                          |
| UTM and campaigns | How Engage tracks campaigns with UTM parameters, and how traffic is attributed.          |

## How the Copilot uses it

The Copilot knows the four topic names. When a question needs one, the Copilot loads that topic and answers from it. For example, "What is an inverted goal?" loads the **Goals** topic.

The knowledge set holds concepts only. Your site's own figures still come from the [Tools](tools.md). A question like "Which goals converted best last month?" uses both: the concept from the **Goals** topic and the numbers from a goal tool.

## Where to see it

In the Umbraco backoffice, go to the **AI** section > **Knowledge Sets**. **Umbraco Engage** is listed with its four topics. It is read-only, because the text ships with the package.

![The Knowledge Sets list in the AI section, showing Umbraco Engage with four topics](../.gitbook/assets/ai-knowledge-sets-list.png)

## Knowledge set and Contexts

A Context is a resource you write and attach to an agent yourself, for example tone-of-voice rules. The knowledge set does not replace Contexts. Use a Context for rules that are specific to your site or your team. See [Example: A Marketer Agent](../using-umbraco-engage-ai/example-marketer-agent.md).
