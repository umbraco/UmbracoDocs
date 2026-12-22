---
description: >-
    Personal context lets each user add their own AI Contexts and resources, so agents and prompts follow their preferences.
---

# Personal Context

Personal context is a set of AI Contexts and resources that belongs to one user. Each user builds it in their user profile. When a prompt or agent allows it, Umbraco adds the user's personal context to the run. It goes next to the contexts the prompt or agent already uses.

{% hint style="info" %}
Personal context is available from Umbraco.AI 18.11.0. The **Include Personal Context** setting is available from Umbraco.AI.Agent 18.6.0 and Umbraco.AI.Prompt 18.6.0.
{% endhint %}

Use personal context for things that follow the person, such as "I write product pages with the material first, then sizes". An admin sets up [Contexts](contexts.md) for everyone. A user sets up personal context for themselves.

## What a User Can Add

Users manage personal context in the **Your AI** box. Select your avatar to open the user profile.

![The Your AI box in the user profile, with Contexts, Resources, and the memory switch](../.gitbook/assets/your-ai-profile.png)

* **Contexts** are existing AI Contexts. A user can pick only the contexts they can list. If a context is deleted later, it drops out of every user's personal context.
* **Resources** are the user's own notes and files. They use the same resource types as the resources on a context or a Copilot Workspace project.

Changes save at once. The profile has no **Save** button.

## Always and On-Demand Resources

Each personal resource has an injection mode.

| Mode          | What happens                                                                                          |
| ------------- | ----------------------------------------------------------------------------------------------------- |
| **Always**    | The resource goes into the system prompt on every run. It costs prompt size on every run.             |
| **On-Demand** | The model looks the resource up when needed, with the same lookup tools used for AI Context resources. |

There is no size limit on personal resources beyond what AI Context resources already allow. Keep **Always** resources short.

A context the user picks that the prompt or agent already uses is loaded once.

## Which Runs Use Personal Context

A run loads the signed-in user's personal context only when the prompt or agent allows it.

| Feature                  | Setting                                                  | Default |
| ------------------------ | -------------------------------------------------------- | ------- |
| Standard agent           | **Include Personal Context** on the agent's **Settings** | On      |
| Prompt                   | **Include Personal Context** on the prompt's **Settings** | Off     |
| Inline agent built in code | `WithPersonalContext()` on `AIInlineAgentBuilder`      | Off     |

Prompts are off by default because many prompts need a fixed output format. A user's preferences can break that format.

Personal context is never loaded for:

* Unattended runs, such as Umbraco Automate actions and agent or prompt test runs.
* Runs with no backoffice user.

The personal context is always the context of the user who sends the turn.

## Site Switch

An admin can turn personal context off for the whole site with the **Personal Context** switch on the **AI** > **Settings** screen. When it is off, no run loads personal context. Stored contexts and resources are kept and load again when the switch is back on. The **Your AI** box hides the **Contexts** and **Resources** rows and shows a note.

The switch is on by default. See [Managing Settings](../backoffice/managing-settings.md#personal-context).

The site memory switches and the personal memory switch don't affect personal context. See [Agent Memory](../add-ons/agent/memory.md).

## Notes for One Agent

Personal context is the same for every agent and prompt the user runs. Nothing limits a resource to one agent.

To write a note for one agent, add an **On-Demand** resource named for that agent, for example "SEO agent: how I like meta descriptions". Other agents see only the name of the resource.

## Data Handling

* Personal context is stored in the Umbraco database, per user.
* Deleting a user, or erasing the user's AI data from **Users**, deletes their personal context.
* Umbraco Deploy never deploys personal context. The **Include Personal Context** setting on a prompt or agent does deploy, with the prompt or agent.
* The text of a loaded resource is sent to the AI provider as part of the prompt, like any other context.

## Related

* [Contexts](contexts.md) - Contexts that admins manage
* [Agent Memory](../add-ons/agent/memory.md) - Facts that agents save as users chat
* [Managing Settings](../backoffice/managing-settings.md) - The site switch
