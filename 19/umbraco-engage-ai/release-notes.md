---
description: Get an overview of the changes in each version of Umbraco Engage AI.
---

# Release Notes

This article summarizes the changes in each version of Umbraco Engage AI. Version requirement changes are noted with the release that introduces them.

## Release History

### [19.0.0](https://www.nuget.org/packages/Umbraco.Engage.AI/19.0.0) (December 10th 2026)

First release of Umbraco Engage AI for Umbraco 19.

**Read tools**

* The read-only Engage tools let a Copilot agent answer questions about analytics, goals, segments, personas, customer journeys, campaigns, and A/B tests. See [Tools](getting-started/tools.md).
* A read tool checks that the site's Engage license includes the feature its data comes from: Analytics, Personalization, or A/B testing. If the feature is missing, the tool returns no data and says which read tools still work on that license.

**Copilot**

* An Engage knowledge set gives the Copilot background on Engage concepts: goals, segments, and UTM campaigns. It needs no setup. See [Knowledge Set](getting-started/knowledge-set.md).
* In the Engage section, the Copilot sidebar button shows on item editors that open as a page.

**Write tools**

* Seven write tools let a Copilot agent create campaign groups, customer journeys, goals, persona groups, personalizations, segments, and traffic filters. Each item starts switched off or unused. See [Write Tools](getting-started/write-tools.md).
* The write tools are grouped under the **Engage Write** permission on the agent and run from Copilot Workspace.
* A write tool checks the signed-in user's Engage section access, the site's Engage license, and the user's Engage permission before it saves.
* Every write tool call is logged to the Umbraco log, including refused, cancelled, and failed calls.

**Version requirements**

* `Umbraco.AI.Agent.Startup` 19.0.0 or later.
* Umbraco Engage 19.0.0 or later.
* Umbraco CMS 19.0.0 or later.
