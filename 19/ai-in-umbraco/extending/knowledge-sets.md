---
description: >-
  Ship background knowledge about your product to the AI by dropping a decorated
  class into your package.
---

# Knowledge Sets

A knowledge set is a collection of background knowledge about a subject — for example, a product such as Umbraco Engage. It is defined in code and shipped inside a package, so the AI can draw on it.

A package author ships knowledge by dropping a single decorated class into an assembly. The set is discovered at startup. Once the set is assigned to an agent or a prompt, its content flows to the model on demand.

Knowledge sets are the content complement to [Contexts](../concepts/contexts.md): context resource types define the _shape_ of context, while knowledge sets provide ready-made _content_.

## Overview

Each knowledge set:

* Has a stable ID, a display name, and an optional description and icon
* Contains one or more **items** (shown as "Topics" in the backoffice), each a chunk of markdown
* Is auto-discovered at startup via the `[AIKnowledgeSet]` attribute — no registration code
* Is opt-in — a set is only used by the agents and prompts it's assigned to
* Is surfaced **on demand** — the model retrieves an item's content only when it is relevant

## How It Works

Assigned knowledge sets flow through the same context resolution pipeline as contexts. For each request, the AI is shown a grouped list of the items in the sets assigned to the agent or prompt. Each item's name and description act as a breadcrumb. The model then pulls an item's full markdown content only when it decides the item is relevant. Item content is produced lazily, so listing a set never loads its content.

## Creating a Knowledge Set

Derive from `AIKnowledgeSetBase`, decorate the class with `[AIKnowledgeSet]`, and override `GetItemsAsync` to return the items. Use `AIKnowledgeSetItem.FromContent` for static markdown:

{% code title="EngageKnowledgeSet.cs" %}
```csharp
using Umbraco.AI.Core.Contexts.KnowledgeSets;

[AIKnowledgeSet("umbraco-engage", "Umbraco Engage",
    Description = "Background knowledge about Umbraco Engage.",
    Icon = "icon-book")]
public sealed class EngageKnowledgeSet : AIKnowledgeSetBase
{
    public override Task<IReadOnlyList<AIKnowledgeSetItem>> GetItemsAsync(
        CancellationToken cancellationToken = default)
    {
        IReadOnlyList<AIKnowledgeSetItem> items =
        [
            AIKnowledgeSetItem.FromContent(
                key: "goals",
                name: "Goals",
                content: "# Goals\nEngage goals let you track conversions across a visit...",
                description: "How goals work in Umbraco Engage."),
        ];

        return Task.FromResult(items);
    }
}
```
{% endcode %}

On startup, the class is discovered. Once you assign the set to an agent or a prompt, its items become knowledge the AI can draw on there.

### Loading Content Dynamically

`FromContent` wraps a literal string. When an item's content needs to be built at request time — for example loaded from a service — set `GetContentAsync` directly instead. The producer is invoked lazily, only when the content is retrieved:

{% code title="Dynamic item" %}
```csharp
new AIKnowledgeSetItem
{
    Key = "segments",
    Name = "Segments",
    Description = "The audience segments configured on this site.",
    GetContentAsync = async token => await _segmentService.GetSegmentsMarkdownAsync(token),
}
```
{% endcode %}

## AIKnowledgeSetItem

| Property          | Type                                    | Description                                                                                                              |
| ----------------- | --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `Key`             | `string`                                | Stable, URL-safe identity within the set (for example `"goals"`). Keep it stable across renames.                         |
| `Name`            | `string`                                | Display name, shown in the backoffice.                                                                                   |
| `Description`     | `string?`                               | The breadcrumb the AI sees when the item is advertised — write it to help the model decide whether to retrieve the item. |
| `GetContentAsync` | `Func<CancellationToken, Task<string>>` | Lazily produces the markdown content, injected as-is when retrieved.                                                     |

## Registration

Knowledge sets are auto-discovered via the `[AIKnowledgeSet]` attribute and the `IDiscoverable` interface. No manual registration is needed.

To turn off a set shipped by another package, exclude it in a Composer:

{% code title="KnowledgeSetComposer.cs" %}
```csharp
using Umbraco.AI.Extensions;
using Umbraco.Cms.Core.Composing;
using Umbraco.Cms.Core.DependencyInjection;

public class KnowledgeSetComposer : IComposer
{
    public void Compose(IUmbracoBuilder builder)
    {
        builder.AIKnowledgeSets()
            .Exclude<ThirdPartyKnowledgeSet>();
    }
}
```
{% endcode %}

The builder also exposes `.Add<T>()`, but you rarely need it. A decorated set is already registered by discovery. `.Add<T>()` only helps for the uncommon case of a set that implements `IAIKnowledgeSet` directly, without the `[AIKnowledgeSet]` attribute.

## Assigning Knowledge Sets

A knowledge set reaches the AI only through the agents and prompts it's assigned to. Plain chat requests, orchestrated agents, and agents or prompts without assigned sets get no knowledge set content.

In the backoffice, use the **Knowledge** field below **Contexts** on a standard agent or a prompt. Tests and test variations have the same field. A test's list replaces the list of the agent or prompt it runs. The field only shows when at least one knowledge set is installed, or when the item already holds knowledge set IDs.

In code, use the set's ID, for example `umbraco-engage`:

| Where | Property or method |
| --- | --- |
| Standard agent | `AIStandardAgentConfig.KnowledgeSetIds` |
| Prompt | `AIPrompt.KnowledgeSetIds` |
| One agent run | `AIAgentExecutionOptions.KnowledgeSetIdsOverride` |
| One prompt run | `AIPromptExecutionOptions.KnowledgeSetIdsOverride` |
| Inline agent | `WithKnowledgeSets(...)` or `SetKnowledgeSets(...)` on the builder |

An override replaces the assigned list for that run. An empty override list means the run gets no knowledge. An ID that matches no installed set is skipped, for example after the package that shipped it is removed. In the backoffice, the **Knowledge** field shows such a set as missing so you can remove it.

When a site upgrades to version 19, every installed set is assigned once to the existing standard agents and prompts that have none.

## Viewing Installed Knowledge Sets

Installed sets appear under **AI Configuration > Knowledge Sets** in the backoffice. The menu item only shows when at least one knowledge set is installed. This view is read-only: you can browse the installed sets and open a topic to inspect its content. Knowledge sets are defined in code, so they cannot be created or edited from the backoffice.

## Related

* [Contexts](../concepts/contexts.md) - Injecting brand voice, guidelines, and content into AI operations
* [Custom Tools](tools/) - Give AI agents actions to perform
