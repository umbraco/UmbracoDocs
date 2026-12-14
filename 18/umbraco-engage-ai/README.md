---
description: >-
  Ask your Umbraco Engage data questions in plain language, from a Copilot chat
  inside the backoffice.
---

# Umbraco Engage AI

Umbraco Engage AI brings a marketing-focused Copilot into Umbraco Engage. A marketer can ask questions in plain language instead of navigating dashboards. Questions can cover campaigns, segments, goals, personas, traffic, and A/B tests, with the answer coming from the same data Engage already collects.

Umbraco Engage AI reports and explains your Engage data. With the **Engage Write** permission, an agent can also create Engage items. Every item it creates starts switched off or unused. See [Write Tools](getting-started/write-tools.md).

![The Copilot sidebar open in the Engage section, answering a campaign question](.gitbook/assets/sidebar-01-campaigns.png)

## What it does

With Umbraco Engage AI installed, the Engage section is registered as Copilot-compatible, the same mechanism the Content and Media sections use. A set of Engage-specific tools becomes available to any agent granted access to them. See the full [Tools](getting-started/tools.md) reference for what each one answers.

It also adds an Engage knowledge set, which gives the Copilot background on Engage concepts such as goals, segments, and UTM campaigns. See [Knowledge Set](getting-started/knowledge-set.md).

## Key features

* **Plain-language marketing questions.** Skip the dashboard: ask things like "Which campaign is giving us the best return right now?"
* **Explains, not only reports.** Dedicated tools explain what a segment, goal, or persona means and how it's scored, rather than only naming what it is.
* **Works from either Copilot surface.** The same agent and read tools answer from the Copilot sidebar and from Copilot Workspace. The write tools run only in Copilot Workspace. See [Asking Engage Questions](using-umbraco-engage-ai/asking-engage-questions.md).
* **Configurable, not fixed.** The agent's Instructions, AI Profile (model), and any attached Context resources shape tone and behavior. None of the answer format is hardcoded into Umbraco Engage AI itself.

## Packages

| Package                    | Purpose                                                                            |
| -------------------------- | ---------------------------------------------------------------------------------- |
| `Umbraco.AI.Agent.Startup` | Agent runtime, required to run any Copilot agent.                                  |
| `Umbraco.AI.Agent.Copilot` | The Copilot sidebar UI.                                                            |
| `Umbraco.Engage.AI`        | This package. Registers the Engage section for Copilot and ships the Engage tools. |

## Next steps

* [Installation](getting-started/installation.md). Install the packages and set up an agent.
* [Tools](getting-started/tools.md). The full list of tools and what each one answers.
* [Write Tools](getting-started/write-tools.md). The tools that create Engage items, and what each item starts as.
* [Knowledge Set](getting-started/knowledge-set.md). The built-in background on Engage concepts.
* [Asking Engage Questions](using-umbraco-engage-ai/asking-engage-questions.md). Example prompts, from either Copilot surface.
* [Example: A Marketer Agent](using-umbraco-engage-ai/example-marketer-agent.md). Profile, instructions, context, and a guardrail, put together as one configuration to copy.
