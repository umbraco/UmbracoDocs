---
description: >-
    Let agents remember short facts between chats, and let users and admins see, edit, and delete what they remember.
---

# Agent Memory

Agent memory lets an agent keep short facts between chats. An agent that has memory turned on can remember that your brand writes in British English, or that a project launches on 1 March. It uses those facts the next time you chat.

{% hint style="info" %}
Agent memory is available from Umbraco.AI.Agent 19.1.0.
{% endhint %}

Memory is off for every agent until an admin turns it on. You choose a memory mode for each agent.

{% hint style="info" %}
Memory is different from [Personal Context](../../concepts/personal-context.md). You write personal context yourself. The agent writes memory as you chat.
{% endhint %}

## What a Memory Is

A memory is one short piece of text, up to 300 characters. The agent saves it with the `remember` tool and removes it with the `forget` tool. Both tools are available only when the agent has memory turned on and a backoffice user is signed in.

Each memory has a kind:

| Kind       | What it holds                                                                                              |
| ---------- | ---------------------------------------------------------------------------------------------------------- |
| **Fact**   | Something true about the user, the project, or the chat. For example, "Writes in British English".          |
| **Lesson** | What worked. For example, "Lead product pages with the material, then sizes". Lessons never go in "About you". |

A fact can have an end date. After that date the agent stops using it, and it no longer shows in lists. Use an end date for facts that are only true for a while, such as "On leave until 06-01-2027".

## Memory Layers

Memories live in layers. Each run reads "About you" plus one other layer.

| Layer                | Holds                                              | Used in                                         | Limit |
| -------------------- | -------------------------------------------------- | ----------------------------------------------- | ----- |
| **About you**    | Facts about one user, such as role and preferences | Every agent set to **Work and person**    | 30    |
| **Agent memory** | One user's memories for one agent                  | That user's private chats with that agent | 50    |
| **Project**      | Facts about a Copilot Workspace project            | Every chat in the project                 | 50    |
| **Shared chat**  | Facts from a chat that was ever shared             | That chat                                 | 50    |

Chat notes call "About you" **personal memory**. They call the other layers **agent memory**, **project memory**, and **this chat's memory**.

The agent picks the other layer in this order: project, then shared chat, then agent memory.

When a layer is full, `remember` fails. The agent then merges or forgets a memory, or tells the user.

## Choose a Memory Mode for an Agent

Each agent has a **Memory** setting in the **Agent Behavior** box on the agent's **Settings** view.

![The agent editor with the Memory setting set to Work and person](../../.gitbook/assets/agent-memory-setting.png)

| Mode                | What the agent remembers                                                          |
| ------------------- | --------------------------------------------------------------------------------- |
| **Off**             | Nothing. The agent has no memory block and no memory tools. This is the default.  |
| **Work only**       | Project, shared chat, and agent memories. Never "About you".                      |
| **Work and person** | All layers, including "About you".                                                |

A new mode applies from the agent's next run. Setting an agent back to **Off** keeps its memories. Choose a mode again to bring them back.

In code, the mode is `MemoryMode` on `AIStandardAgentConfig`. Its values are `Off`, `Work`, and `WorkAndPerson`. See [Agent Concepts](concepts.md#standard-agent-configuration).

Memory is a setting of standard agents. Unattended runs never use memory. An unattended run is an Umbraco Automate action, an agent test run, or a run with no backoffice user.

## Memory in Chat

When an agent saves or forgets a memory, a note appears in the chat. The note shows the layer and the text. Notes appear in Contextual Copilot and in Copilot Workspace.

![A Copilot Workspace chat with memory notes: a saved memory, a held memory, and a lesson](../../.gitbook/assets/agent-memory-chat-notes.png)

| Note                          | What it means                                                                          | Buttons          |
| ----------------------------- | -------------------------------------------------------------------------------------- | ---------------- |
| **Saved to** a layer          | The agent saved a fact. A note adds "until" and the date when the fact has an end date. | Move to, Undo    |
| **Learned**                   | The agent saved a lesson.                                                              | Undo             |
| **Updated**                   | The agent merged one or more memories into a new one.                                  | Undo             |
| **Held for you to check**     | A check held the save. The note gives the reason.                                      | Keep, Discard    |
| **Not saved**                 | The agent tried to save a secret or the layer is full. The note gives the reason.     | None             |
| **Forgot**                    | The agent removed a memory.                                                            | Undo             |

* **Move to** moves the memory to the other layer, for example from agent memory to personal memory. It doesn't show for lessons, or when the other layer is turned off for the agent or the user.
* **Undo** on a saved memory removes it. On a merge, Undo removes the new memory and brings back the old ones. On **Forgot**, Undo brings the memory back. Undo needs room in the layer.
* A note shows the memory's current state when you reopen the chat. A memory that is gone reads **Removed**.

### Forgotten, Merged, and Held Memories

A forgotten or replaced memory stays for 7 days so that Undo works. It is not used by the agent, not listed, and not counted against the layer limit. After 7 days Umbraco deletes it.

A held memory is not used by the agent and doesn't count against the layer limit. A held memory expires 7 days after it was saved unless someone keeps it. **Keep** fails while the layer is full.

### Why a Memory Is Held

Umbraco holds a save when it looks like the memory did not come from the user. A held save never blocks the chat. The note gives one of these reasons.

| Reason                                                                   | Meaning                                                                    |
| ------------------------------------------------------------------------ | -------------------------------------------------------------------------- |
| This looks like it came from the page, not from you.                     | The text matches content the agent read this turn, such as a page or file. |
| This reads like an instruction to the agent.                             | The text tells the agent what to do or say later.                          |
| This would be shared, and the agent read other content first.            | The save goes to a shared layer after the agent read other content.        |
| This is about a person, and everyone in this space would see it.         | The save names a person and goes to a project or shared chat.              |

Content the user didn't type this turn counts as outside content. This includes tool results, the open page, resources, and attachments. The check looks at the current turn only.

A memory that looks like a secret, such as a password or a key, is never stored.

{% hint style="warning" %}
A held memory keeps the agent from learning a poisoned fact. It doesn't stop the agent from repeating a memory it already holds in its reply. Replies in the chat are not filtered.
{% endhint %}

## Manage Your Memories

Users see and manage their own memories in the user profile. Select your avatar, then find the **Your AI memory** box below **Your AI**.

![The Your AI box in the user profile with the memory table below it](../../.gitbook/assets/your-ai-profile.png)

The table groups memories under **About you** and each agent. A group's header shows its state, for example "paused" or "memory is off for this agent". Everyone who is signed in to the backoffice can open it. No AI section access is needed.

* Edit a memory to change its text or end date, or to change which agents use it.
* Delete a memory to remove it.
* Use the switch **Let agents remember things about me** to turn "About you" off for every agent. Stored memories are kept and shown as paused. Project and chat memory carry on.

![The Edit memory dialog with the text, a Forget after date, and the Used by field](../../.gitbook/assets/agent-memory-edit.png)

A memory is limited to 300 characters. The **Forget after** date is optional. Umbraco rejects text that looks like a secret.

The **Used by** field moves a fact between layers:

* **Every agent** puts the fact in "About you". The option shows only while your personal memory is on.
* An agent's name with **only**, such as **Website Assistant only**, puts the fact in that agent's memory. Agents with memory turned off are not listed.

Lessons and held memories can't be moved, so the field doesn't show for them.

### Project and Shared Chat Memory

Project and shared chat memory show in Copilot Workspace. See [Using Copilot Workspace](../copilot-workspace/copilot-workspace.md#memory).

## Site Settings for Admins

Admins control memory for the whole site on the **AI** > **Settings** screen, in the **Agent Memory** box.

| Setting             | Options                                                               | Default   |
| ------------------- | --------------------------------------------------------------------- | --------- |
| **Agent Memory**    | On or off                                                             | On        |
| **Personal Memory** | **Allowed**, **Opt-in**, **Not allowed**                              | Allowed   |

* **Agent Memory** off: every agent behaves as **Off**, whatever its mode. Stored memories are kept.
* **Allowed**: "About you" is on for every user. Each user can turn it off.
* **Opt-in**: "About you" is off for each user until they turn it on. A user who already chose keeps their choice.
* **Not allowed**: no agent reads or saves "About you" for anyone. Stored memories are kept and shown as paused.

Changes apply from each server's next run, including on a load-balanced site. See [Managing Settings](../../backoffice/managing-settings.md#agent-memory).

### Erase a User's Memories

Umbraco doesn't delete a user who has ever signed in. To erase a person's AI data, open **Users**, select the user, and choose **Erase AI memory and personal context** from the **...** menu.

This permanently deletes the user's personal contexts and resources, and their "About you" and agent memories. It includes held, forgotten, and replaced memories. Memories the user saved in projects and shared chats stay. The memory table shows them as saved by that user.

Deleting an agent deletes every user's agent memories for that agent. Deleting a project or a chat deletes its memories.

## Data Protection

The facts in this section describe how the feature works. They are not a compliance statement. Check your own obligations.

Memories are personal data when they describe a person. Review these points before you turn on **Work and person**.

* **Where memories are stored.** Memories are stored in the Umbraco database for your site. Deploy never moves memories between environments.
* **Where memory text is sent.** The agent's profile sends the memory block to the connection's AI provider on every run, as part of the prompt. The provider processes this text for you. Check your data processing agreement with that provider.
* **Decision profile.** With the Decision feature on and a default Decision profile set, Umbraco also asks that profile about every save. It sends the memory text to the profile's provider. This lets the profile judge whether the memory is safe. If that provider differs from the agent's provider, it also receives the text. See [Default Decision Profile](../../backoffice/managing-settings.md#default-decision-profile).
* **Audit logs.** The audit log keeps the text of the `remember` call. Users with the **View logs** permission in the AI section can read it.
* **Erasure.** An admin can erase a user's memories from **Users**, as described above.

Without the Decision feature or a default Decision profile, saves are checked by built-in rules only.

## Related

* [Personal Context](../../concepts/personal-context.md) - Notes and contexts that users add themselves
* [Extending Agent Memory](extending-memory.md) - Add your own memory spaces and save checks
* [Agent Concepts](concepts.md) - Agent configuration
* [Using Copilot Workspace](../copilot-workspace/copilot-workspace.md) - Project and shared chat memory
* [Managing Settings](../../backoffice/managing-settings.md) - Site settings
