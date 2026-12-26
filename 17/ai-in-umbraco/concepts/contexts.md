---
description: >-
  Contexts define brand voice, guidelines, and additional content that get
  injected into AI operations.
---

# Contexts

A context is a collection of resources that provide additional information to AI operations. Contexts enable you to maintain consistent brand voice, inject guidelines, or include relevant content (like retrieval-augmented generation (RAG) data) into every AI request.

## What Contexts Store

| Property    | Description                                  |
| ----------- | -------------------------------------------- |
| `Id`        | Unique identifier (GUID)                     |
| `Alias`     | Unique string for programmatic lookup        |
| `Name`      | Display name shown in the backoffice         |
| `Resources` | Collection of context resources              |
| `Version`   | Current version number (for version history) |

## Context Resources

Each context contains one or more resources. A resource represents a piece of content that gets injected into AI requests.

| Property         | Description                                     |
| ---------------- | ----------------------------------------------- |
| `Id`             | Unique identifier (GUID)                        |
| `ResourceTypeId` | The type of resource (e.g., "text", "document") |
| `Name`           | Display name for the resource                   |
| `Description`    | Optional description                            |
| `SortOrder`      | Controls injection order                        |
| `Settings`       | Type-specific settings                          |
| `InjectionMode`  | When the resource is injected                   |

### Injection Modes

Resources can be injected based on different conditions:

| Mode       | Description                                         |
| ---------- | --------------------------------------------------- |
| `Always`   | Resource is always included (default)               |
| `OnDemand` | Resource is included only when explicitly requested |

Each resource type declares its default mode. Media resources default to `OnDemand`. All other built-in types default to `Always`.

### Media Resources

{% hint style="info" %}
Media resources are available from Umbraco.AI 17.11.0.
{% endhint %}

The `media` resource type sends the details of a media item. When the file holds text, it adds a `## File content` section.

The AI reads `.txt`, `.md`, `.csv`, `.docx`, `.xlsx`, `.pptx` and `.pdf` files. Umbraco.AI stores the text in the database and refreshes it when the file changes. Deleting the media item removes the stored text. PDF text starts every page after the first with a `--- Page N ---` line.

A PDF with no text layer, such as a scan, gives no text. Files over 50 MB are not read.

### Limits on Resource Size

{% hint style="info" %}
Resource size limits and paged reads are available from Umbraco.AI 17.11.0.
{% endhint %}

An `Always` resource over `AIContextOptions.InjectedResourceMaxCharacters` is cut at the last line break before the limit. The default is 20,000 characters. A note names the `get_context_resource` tool and the offset to read on from. A value of `0` or less turns the limit off.

`OnDemand` resources, and `Always` resources that were cut, are read with the `get_context_resource` tool. The tool takes an optional `offset` and `maxCharacters`. The result includes `totalCharacters`, `offset` and `nextOffset`. The `nextOffset` value is `null` on the last page.

The first read of a resource longer than one page also returns `sections`: a contents list built from the Markdown headings in the text. Each entry has a title, a level and the offset where it starts, so the agent can jump to the part it needs. Word headings that use heading styles and PDF bookmarks become headings, so they are listed too. `AIContextOptions.MaxSectionEntries` caps the list at 100 entries by default, dropping the deepest heading levels first.

Set the limits in `appsettings.json`:

{% code title="appsettings.json" %}

```json
{
    "Umbraco": {
        "AI": {
            "MediaText": {
                "MaxFileSizeBytes": 52428800,
                "MaxStoredCharacters": 2000000
            },
            "Contexts": {
                "InjectedResourceMaxCharacters": 20000,
                "FetchPageCharacters": 20000,
                "FetchPageMaxCharacters": 50000
            }
        }
    }
}
```

{% endcode %}

## Using Contexts in Code

### Getting a Context

{% code title="Example.cs" %}
```csharp
public class ContextExample
{
    private readonly IAIContextService _contextService;

    public ContextExample(IAIContextService contextService)
    {
        _contextService = contextService;
    }

    public async Task<AIContext?> GetBrandContext()
    {
        return await _contextService.GetContextByAliasAsync("brand-voice");
    }
}
```
{% endcode %}

### Creating a Context

{% code title="Example.cs" %}
```csharp
using Umbraco.AI.Core.Contexts.ResourceTypes.BuiltIn;

public async Task<AIContext> CreateContext()
{
    var context = new AIContext
    {
        Alias = "brand-guidelines",
        Name = "Brand Guidelines",
        Resources = new List<AIContextResource>
        {
            new AIContextResource
            {
                ResourceTypeId = "text",
                Name = "Tone of Voice",
                Description = "Writing style guidelines",
                SortOrder = 0,
                Settings = new TextResourceSettings
                {
                    Content = "Always use a friendly, professional tone..."
                }
            }
        }
    };

    return await _contextService.SaveContextAsync(context);
}
```
{% endcode %}

## How Context Injection Works

When an AI operation executes with contexts:

1. All associated contexts are retrieved.
2. Resources are sorted by `SortOrder`.
3. Resources with matching `InjectionMode` are selected.
4. Resource content is formatted and injected into the system message.
5. The AI model receives the enriched request.

When multiple contexts are used, they are processed in the order they are listed. Within each context, resources are processed by `SortOrder`, and all resource content is concatenated into the system context.

## Managing Contexts

### Via Backoffice

You can create, edit, and delete contexts through the backoffice. See [Managing Contexts](../backoffice/managing-contexts.md) for step-by-step instructions.

### Via Code

For programmatic context management, see the [IAIContextService](../reference/services/ai-context-service.md) reference.

## Personal Context

{% hint style="info" %}
Personal context is available from Umbraco.AI 17.11.0.
{% endhint %}

Users can also pick AI Contexts for themselves, and add their own resources, in their user profile. Prompts and agents that allow it load them next to the contexts you set up. See [Personal Context](personal-context.md).

## Version History

Contexts support version history. Every time you save a context, a new version is created. You can:

* View the version history.
* Compare different versions.
* Roll back to a previous version.

See [Version History](versioning.md) for more information.

## Related

* [Profiles](profiles.md) - Use contexts with AI profiles
* [Personal Context](personal-context.md) - Contexts and resources that belong to one user
* [Version History](versioning.md) - Track context changes over time
* [Managing Contexts](../backoffice/managing-contexts.md) - Backoffice guide
* [Knowledge Sets](../extending/knowledge-sets.md) - Ship background knowledge from a package in code
