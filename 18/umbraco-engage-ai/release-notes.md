---
description: Get an overview of the changes in each version of Umbraco Engage AI.
---

# Release Notes

This article summarizes the changes in each version of Umbraco Engage AI. Version requirement changes are noted with the release that introduces them.

## Release History

### [18.1.0](https://www.nuget.org/packages/Umbraco.Engage.AI/18.1.0) (December 10th 2026)

**Write tools**

* Seven write tools let a Copilot agent create campaign groups, customer journeys, goals, persona groups, personalizations, segments, and traffic filters. Each item starts switched off or unused. See [Write Tools](getting-started/write-tools.md).
* The write tools are grouped under the new **Engage Write** permission on the agent.
* A write tool checks the signed-in user's Engage section access, the site's Engage license, and the user's Engage permission before it saves.
* Runs without a signed-in backoffice user, such as Umbraco Automate, are refused.
* Every write tool call is logged to the Umbraco log, including refused, cancelled, and failed calls.

**Read tools**

* A read tool checks that the site's Engage license includes the feature its data comes from: Analytics, Personalization, or A/B testing. If the feature is missing, the tool returns no data and says which read tools still work on that license.
* The A/B tests tool needs only A/B testing. Without Analytics, it leaves out each test's goal name.
* The summary tool needs only Analytics. Without Personalization, it leaves out the top campaign.

**Copilot**

* An Engage knowledge set gives the Copilot background on Engage concepts: goals, segments, and UTM campaigns. It needs no setup. See [Knowledge Set](getting-started/knowledge-set.md).
* In the Engage section, the Copilot sidebar button shows on item editors that open as a page.

**Version requirements**

* `Umbraco.AI.Agent.Startup` 18.2.0 or later.
* Umbraco Engage 18.3.1 or later.
* Umbraco CMS 18.0.0 or later.

### [18.0.0](https://www.nuget.org/packages/Umbraco.Engage.AI/18.0.0)

* First release of Umbraco Engage AI for Umbraco 18, with the read-only Engage tools. See [Tools](getting-started/tools.md).
