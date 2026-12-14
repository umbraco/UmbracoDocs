---
description: >-
  Let a Copilot agent create Umbraco Engage items for you. Every item starts
  switched off or unused, so visitors see no change until you act.
---

# Write Tools

Umbraco Engage AI ships seven write tools, grouped under the **Engage Write** permission. An agent granted this permission can create campaign groups, customer journeys, goals, persona groups, personalizations, segments, and traffic filters. Every item starts switched off or unused, so no visitor is affected until you switch it on or use it in Engage.

{% hint style="info" %}
Write tools are available from Umbraco Engage AI 18.1.
{% endhint %}

The write tools only create items. They don't edit or delete anything in Engage.

## Requirements

* Umbraco Engage 18.3.1 or later, installed and licensed.
* `Umbraco.AI.Agent.Startup` 18.2.0 or later.
* Umbraco CMS 18.0.0 or later.
* An agent with the **Engage Write** permission enabled. In the **AI** section, open the agent, go to the **Governance** tab, and enable **Engage Write** under **Allowed Tool Scopes**. See [Installation](installation.md) for the agent setup.
* The `Umbraco.AI.Agent.Copilot.Workspace` package, with the agent available in Copilot Workspace. The Copilot sidebar does not offer the write tools. See [Where to run the write tools](#where-to-run-the-write-tools).
* A signed-in backoffice user with access to the Engage section and the Engage permission each tool needs. See [Permissions and license](#permissions-and-license).

## The tools

| Tool                             | Creates                                                                  | How the item starts                                                                       |
| -------------------------------- | ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------- |
| `engage_create_campaign_group`   | A campaign group, with one campaign per Urchin Tracking Module (UTM) pattern | No scoring. Visitors are only scored on a campaign group after you set its persona or customer journey scores in Engage. |
| `engage_create_customer_journey` | A customer journey with its steps                                        | Unused. Nothing refers to the customer journey yet.                                       |
| `engage_create_goal`             | A Pageview, Event, or Custom code goal                                   | Inactive. The goal records nothing until you switch it on in **Settings** > **Goals**.    |
| `engage_create_persona_group`    | A persona group with its personas                                        | Unused. Nothing refers to the persona group yet.                                          |
| `engage_create_personalization`  | A CSS or JavaScript personalization for an existing segment              | Inactive and not started. Engage never applies an inactive personalization for visitors. |
| `engage_create_segment`          | A segment from device, browser, location, session, time, member, or visited-page rules | Unused. Visitors see no difference until a personalization uses the segment. |
| `engage_create_traffic_filter`   | A traffic filter that blocks matching visits from analytics              | Inactive. Analytics keeps recording matching visits until you switch the filter on.       |

Umbraco.AI can pause a tool call and ask you to approve it in the chat before it runs. None of the seven write tools asks for this approval. Each item starts switched off or unused, and you can remove it again in Engage.

## Preview before the item is saved

Each tool can run as a preview. A preview checks the input and describes the item, without saving anything. When the agent fills in details you didn't give, it shows the preview first and asks you to confirm.

A tool refuses a name that an item of the same kind already uses, unless you ask for a duplicate. The comparison ignores case and surrounding spaces.

## Permissions and license

A write tool checks the signed-in user and the site before it saves anything. The checks run in this order:

1. A signed-in backoffice user. See [Unattended runs are refused](#unattended-runs-are-refused).
2. Access to the Engage section.
3. A supported Umbraco Engage version.
4. The Engage license feature the item needs.
5. The Engage permission the item needs, granted by at least one of the user's groups.

| Tool                             | Engage permission | License feature |
| -------------------------------- | ----------------- | --------------- |
| `engage_create_campaign_group`   | Personalization   | Personalization |
| `engage_create_customer_journey` | Personalization   | Personalization |
| `engage_create_goal`             | Settings          | Analytics       |
| `engage_create_persona_group`    | Personalization   | Personalization |
| `engage_create_personalization`  | Personalization   | Personalization |
| `engage_create_segment`          | Personalization   | Personalization |
| `engage_create_traffic_filter`   | Settings          | None            |

You grant these permissions on the user group. In the **Users** section, open the user group and find the **Engage** permissions. Under **Personalization** or **Settings**, enable **Write**.

When a check fails, the tool saves nothing and the agent receives the reason, for example:

* "The current user does not have access to the Engage section, so nothing was saved."
* "This site's Engage license does not include Personalization, so nothing was saved."
* "None of the current user's groups has Engage Settings permission, so nothing was saved."

## Unattended runs are refused

A write tool only saves on behalf of a signed-in backoffice user. Runs without one are refused, for example an agent started by Umbraco Automate or another background process. The tool saves nothing and tells the agent that no signed-in backoffice user was found.

## Where to run the write tools

Run the write tools from Copilot Workspace. The Copilot sidebar does not offer them. On the sidebar, Umbraco.AI leaves out every backend tool that changes data, whatever permissions the agent has. The read tools work on both surfaces.

To use the write tools:

1. Install the `Umbraco.AI.Agent.Copilot.Workspace` package. See [Step 1 of the Installation article](installation.md#step-1-install-the-packages).
2. On the agent's **Availability** tab, enable **Copilot Workspace**. See [Step 6 of the Installation article](installation.md#step-6-make-the-agent-available-where-you-want-it).

An agent that is only on the Copilot sidebar can answer Engage questions but cannot create Engage items.

## Who created an item

Each item records the backoffice user who asked for it and when.

Every write tool call also adds one entry to the Umbraco log. The entry names the tool, the signed-in user, the item, and the outcome. Refused, cancelled, and failed calls are logged too. To find the entries, search for `Engage copilot write` in **Settings** > **Log Viewer**.
