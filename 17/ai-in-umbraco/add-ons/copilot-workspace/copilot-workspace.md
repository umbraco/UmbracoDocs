---
description: >-
    Using Copilot Workspace: conversations, projects, the context panel, and archived conversations.
---

# Using Copilot Workspace

Copilot Workspace is a full backoffice section for AI conversations, opened via the **Copilot** entry in the section rail. Unlike the [Contextual Copilot](../agent-copilot/copilot.md) sidebar, conversations here are not tied to a single content or media item. They persist across sessions and can span whatever you need help with.

## The Workspace Layout

Copilot Workspace uses a three-region layout:

- **Sidebar** - Projects and recent conversations, with search.
- **Center** - The active chat.
- **Context panel** - Instructions, contexts, and resources grounding the current conversation (collapsible).

Before you open a conversation, the sidebar shows a launcher. Use it to start a new chat or pick up a recent one:

![The Copilot Workspace launcher with New chat, New project, and a list of recent conversations](../../.gitbook/assets/copilot-workspace-launcher.png)

## Starting a Conversation

Use **New chat** to start an unsaved conversation, or **New chat in a project** to start one inside a specific [project](#projects). A conversation is only persisted once you send its first message.

## Conversations

Each conversation in the sidebar supports the following actions via its **...** menu:

- **Pin** / **Unpin** - Keep important conversations at the top.
- **Rename** - Give a conversation a custom title (conversations are auto-titled otherwise).
- **Move to project...** - Attach or move a conversation to a project.
- **Archive** - Remove a conversation from the active list without deleting it.
- **Delete** - Permanently remove a conversation.

![The conversation actions menu, showing Pin, Rename, Move to project, Archive, and Delete](../../.gitbook/assets/copilot-workspace-conversation-actions.png)

### Archived Conversations

Archiving hides a conversation from your active lists without deleting it. Archived conversations are grouped under **Archived** in the sidebar and are read-only until restored:

![The Archived group in the sidebar, with a conversation showing a read-only notice](../../.gitbook/assets/copilot-workspace-archived.png)

### Shared Conversations

You can share a conversation with other backoffice users from the **Shared with** section of the context panel. They can read it but not change it. Conversations shared with you appear under **Shared with me** in the sidebar. See [Sharing Conversations](sharing-conversations.md).

## Projects

A project groups related conversations under shared instructions and reusable context. Anything you attach to a project is inherited by every conversation inside it:

- **Instructions** - Guidance applied to every conversation in the project (for example, "Talk like a pirate" or brand-specific tone rules).
- **Contexts** - Existing [AI Contexts](../../concepts/contexts.md), such as brand voice guidelines.
- **Resources** - Attached content, files, or other resources, each with an injection mode (for example, **Always** included, or resolved on demand).

![The project editor, showing Description, Instructions, Contexts, and Resources fields](../../.gitbook/assets/copilot-workspace-project.png)

Create a project with **New project** in the sidebar, or via the top-level create menu. Deleting a project detaches its conversations rather than deleting them.

## Memory

{% hint style="info" %}
Project and shared chat memory are available from Umbraco.AI.Agent.Copilot.Workspace 17.5.0.
{% endhint %}

Agents with memory turned on save short facts as you chat. See [Agent Memory](../agent/memory.md) for how memory works. Workspace shows two layers of it.

### Project Memory

A project has a **Memory** tab, between **Details** and **Info**. Every chat in the project reads and adds to the project's memory, whether the chat is shared or not.

![The Memory tab of a project, with a held memory and Keep and Discard buttons](../../.gitbook/assets/copilot-workspace-project-memory.png)

* Select the edit icon to change a memory's text or end date.
* Select the delete icon to remove a memory.
* A held memory is listed first with a **Held** tag. Hover over the tag to see the reason. Use **Keep** or **Discard**. The badge on the tab counts held memories only.
* **Keep** fails with an error while the project's memory is full. Delete or edit a memory first.

A project holds up to 50 active memories. Only the project's owner can change them.

### Shared Chat Memory

A chat outside a project that you have shared gets its own memory. It shows in the **Memory** section of the context panel, below **Shared with**. A chat that was never shared doesn't show the section.

![The Memory section in the context panel of a shared chat](../../.gitbook/assets/copilot-workspace-shared-chat-memory.png)

* A chat keeps its own memory after its first share, even when you stop sharing it.
* The owner can change the chat's memory. A person with an active **Live** share can read it but not change it.
* A person with a **Snapshot** share, or a share you stopped, doesn't see the section.
* A person you share a project chat with never sees the project's memory list. They only see the replies.

{% hint style="info" %}
Replies are shaped by the owner's memory. When you share a chat that has memory, Workspace warns you that the person you share with will see replies shaped by your memory.
{% endhint %}

## The Context Panel

While chatting, the context panel on the right shows what's grounding the current conversation. This includes the project's instructions, contexts, and resources (if the conversation belongs to a project), plus anything attached directly to the conversation itself. Collapse it for more chat space, or expand it to review or edit what the agent can see:

![The three-region Copilot Workspace layout: sidebar, chat, and an expanded context panel showing Instructions, Contexts, and Resources](../../.gitbook/assets/copilot-workspace-chat.png)

## Backend Tools and Approvals

Copilot Workspace isn't scoped to a single open item. Its agents on the `copilot-workspace` surface can be granted broader tool permissions than Contextual Copilot allows. This includes backend tools that create, update, publish, or delete content and media anywhere on the site.

Copilot Workspace only stops to ask for approval when a change is something editors can't undo themselves:

| Tier                   | What happens                                                                  | Built-in tools |
| ---------------------- | ----------------------------------------------------------------------------- | -------------- |
| Runs without asking    | Saves a draft. Version history can roll it back, so the agent doesn't stop.   | `create_umbraco_content`, `update_umbraco_content`, `set_umbraco_content_value`, `clear_umbraco_content_value`, `add_umbraco_content_item`, `remove_umbraco_content_item`, `move_umbraco_content_item`, `create_umbraco_media`, `update_umbraco_media` |
| Asks for approval once | Changes what the public sees, or removes an item. The editor approves or denies the named action. | `publish_umbraco_content`, `unpublish_umbraco_content`, `delete_umbraco_content`, `delete_umbraco_media` |

The approval message names the item, for example "Publish 'Home', making it live." Delete tools move items to the recycle bin.

Tools only run if the agent is allowed to use them. Both tiers belong to the destructive `content-write` and `media-write` scopes, so an agent needs those scopes (or the specific tools) granted first. Custom tools choose their tier with the [`RequiresApproval`](../../extending/tools/creating-a-tool.md#step-3-configure-the-aitool-attribute) setting.

{% hint style="warning" %}

Review tool permissions carefully for agents used in Copilot Workspace. See [Agent Tool Permissions](../agent/permissions.md) for how to scope destructive tools to the right agents and user groups.

{% endhint %}

## Configuring Copilot Workspace Agents

Any agent in the **AI > Agents** backoffice section that is associated with the **Copilot Workspace** surface becomes available in the Workspace. Tick **Copilot Workspace** in the agent's **Surfaces** selection to opt it in.

Unlike Contextual Copilot, where availability also depends on the current section and entity type, Copilot Workspace availability depends only on this surface opt-in. An agent enabled here is available in every conversation and project. If no agent is enabled, the Workspace shows an empty state guiding you to enable one. If multiple agents are enabled, Copilot Workspace can auto-select the most relevant one per prompt, the same way [Auto Mode](../agent-copilot/copilot.md#auto-mode-and-agent-routing) works for Contextual Copilot.

An agent limited to user groups only appears for members of those groups. See [Limiting an Agent to User Groups](../agent/permissions.md#limiting-an-agent-to-user-groups).

A conversation stays readable after its agent is limited to groups you aren't in. What happens when you send a new message depends on how the conversation chose its agent:

- **You picked the agent** - The message is refused with the error "The specified agent is not available to you."
- **Automatic selection** - The message goes to another agent you can use.

When no agent is available to you at all, the message box shows **No agents available** when you open the conversation.

![A Copilot Workspace chat refusing a new message with the error 'The specified agent is not available to you'. Its agent is now limited to a group the user isn't in](../../.gitbook/assets/copilot-workspace-agent-not-available.png)

## Related

- [Contextual Copilot](../agent-copilot/copilot.md) - The contextual sidebar, scoped to the item you have open
- [Sharing Conversations](sharing-conversations.md) - Share a conversation with colleagues
- [Agent Tool Permissions](../agent/permissions.md) - Scoping tool access, including destructive backend tools
- [AI Contexts](../../concepts/contexts.md) - Brand voice and guidelines
