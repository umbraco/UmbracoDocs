---
description: >-
  Ask questions about your Umbraco Commerce store in plain language, from a
  Copilot chat inside the backoffice.
---

# Umbraco Commerce AI

Umbraco Commerce AI adds Commerce-specific tools to the Umbraco AI Copilot. A store owner can ask questions about their shop in plain language instead of searching through orders and dashboards. Questions can cover sales, orders, payments, customers, products, stock, discounts, gift cards, and store configuration.

Umbraco Commerce AI is **read-only**. The Copilot can look at your store data, but it cannot change orders, prices, stock, discounts, or settings.

{% hint style="warning" %}
Umbraco Commerce AI is in beta. Tool names, arguments, and result shapes can change between beta releases. Don't build integrations on them yet.

Report problems and missing features on the [Umbraco Commerce issue tracker](https://github.com/umbraco/Umbraco.Commerce.Issues/issues). Include the tool name, the question you asked, and your Umbraco, Umbraco Commerce, and Umbraco Commerce AI versions.
{% endhint %}

![The Copilot section answering "How's the shop doing this week?" with revenue, orders, and conversion against the previous week](.gitbook/assets/copilot-store-pulse.png)

## What it does

Umbraco Commerce AI registers read-only tools with [Umbraco AI](https://docs.umbraco.com/ai-in-umbraco). The tools are grouped under one tool scope, **Commerce (Read)**. Any agent granted that scope can use them to answer questions about your store. See [Tools](tools.md) for the full list and what each tool answers.

Every tool checks that the signed-in user has access to the **Commerce** section and to the store being asked about. The Copilot sees the same stores the user sees in the backoffice. See [Permissions and Customer Data](permissions-and-customer-data.md) for details.

## Key features

* **Plain-language store questions.** Ask "How's the shop doing this week?" or "What am I about to run out of?" instead of building a report.
* **Answers from live data.** The tools read the same data as the Commerce section and its Analytics dashboard, each time you ask.
* **Explains, not only reports.** Tools explain in plain words when a discount applies and what it gives, and which orders are failing or waiting for capture.
* **Server-side date handling.** Periods such as "this week" or "last month" are resolved on the server, so the AI model never guesses dates. See [Configuration](configuration.md).
* **Configurable agent.** The agent's Instructions, AI Profile, and Contexts shape tone and behavior. See [Example: A Commerce Assistant Agent](example-commerce-assistant-agent.md).

## Requirements

Umbraco Commerce AI follows the Umbraco major version. Use the package version that matches your site.

| Requirement                          | Umbraco 17                | Umbraco 18                |
| ------------------------------------ | ------------------------- | ------------------------- |
| `Umbraco.Commerce.AI`                | `17.0.0-beta1`            | `18.0.0-beta1`            |
| Umbraco Commerce                     | 17.3.0 or later on 17.x   | 18.2.0 or later on 18.x   |
| `Umbraco.AI`                         | 17.8.2 or later on 17.x   | 18.8.2 or later on 18.x   |
| `Umbraco.AI.Agent.Copilot.Workspace` | 17.3.3 or later on 17.x   | 18.3.3 or later on 18.x   |
| An Umbraco AI provider package       | 17.x                      | 18.x                      |

## Packages

| Package                              | Purpose                                                                                       |
| ------------------------------------ | --------------------------------------------------------------------------------------------- |
| `Umbraco.Commerce.AI`                | This package. Ships the Commerce tools and the **Commerce (Read)** tool scope.                |
| `Umbraco.AI`                         | The **AI** section, where you set up connections, profiles, and agents.                       |
| `Umbraco.AI.Agent.Copilot.Workspace` | The **Copilot** section, where you chat with an agent.                                        |
| An Umbraco AI provider package       | The connection to your AI provider, for example `Umbraco.AI.Anthropic` or `Umbraco.AI.OpenAI`. |
| `Umbraco.AI.Agent.Copilot`           | Optional. The **Copilot** sidebar next to the content or media item you're editing. See [Contextual Copilot](https://docs.umbraco.com/ai-in-umbraco/add-ons/agent-copilot). |

`Umbraco.AI`, `Umbraco.AI.Agent.Copilot.Workspace`, and the provider package are not dependencies of `Umbraco.Commerce.AI`. Install them alongside it, or the **AI** and **Copilot** sections don't appear.

## Next steps

* [Installation](installation.md): Install the packages and set up an agent.
* [Tools](tools.md): The full list of tools and the questions each one answers.
* [Asking Commerce Questions](asking-commerce-questions.md): Example questions and how the Copilot handles periods and stores.
* [Example: A Commerce Assistant Agent](example-commerce-assistant-agent.md): A complete agent configuration to copy.
