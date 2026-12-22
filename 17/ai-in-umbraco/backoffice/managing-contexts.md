---
description: >-
    Create and manage AI contexts in the Umbraco backoffice.
---

# Managing Contexts

AI Contexts allow you to define reusable content collections like brand voice guidelines, terminology, and reference materials that get injected into AI operations.

## Accessing Contexts

1. Navigate to the **AI** section in the main navigation.
2. Click **Contexts** in the tree.

![The contexts list showing the Brand Voice context](../.gitbook/assets/backoffice-contexts-list.png)

## Creating a Context

1. Click **Create Context** in the toolbar.
2. Fill in the required fields:

| Field | Description                                                 |
| ----- | ----------------------------------------------------------- |
| Alias | Unique identifier for code references (URL-safe, no spaces) |
| Name  | Display name shown in the backoffice                        |

3. Click **Create**.

![The Create Context form with resource editor](../.gitbook/assets/backoffice-create-context-form.png)

## Adding Resources

Contexts contain one or more resources. Each resource represents a piece of content to inject:

1. In the context editor, click **Add Resource**.
2. Configure the resource:

| Field          | Description                                       |
| -------------- | ------------------------------------------------- |
| Type           | The type of resource (e.g., Text)                 |
| Name           | Display name for organization                     |
| Description    | Optional description                              |
| Content        | The actual content to inject                      |
| Injection Mode | When to inject: Always or On Demand               |
| Sort Order     | Order in which the resource is injected (ascending) |

3. Click **Add**.

![The Select Resource Type dialog](../.gitbook/assets/backoffice-context-add-resource.png)

![The resource details form with name, injection mode, and settings](../.gitbook/assets/backoffice-context-add-resource-details.png)

### Resource Types

| Type         | Use Case                                          |
| ------------ | ------------------------------------------------- |
| **Text**     | Plain text content like guidelines or terminology |
| **Document** | Structured content with metadata                  |
| **URL**      | Web URL resource                                  |
| **Media**    | A media item, including the text of its file      |

### Media Resources

{% hint style="info" %}
Media resources are available from Umbraco.AI 17.11.0.
{% endhint %}

A Media resource points at a media item. The AI gets the item's details and, when the file holds text, the text of the file.

The AI reads these file types:

- Plain text files: `.txt`, `.md` and `.csv`
- Word, Excel and PowerPoint files: `.docx`, `.xlsx` and `.pptx`
- PDF files: `.pdf`

Other file types, such as audio, send the item's details only. A PDF with no text layer, such as a scan, gives no text.

The AI reads the file once and stores its text in the database. The text refreshes when the file changes. Deleting the media item removes the stored text. The AI never gets text from a file that the current user cannot read.

#### Choosing an Injection Mode

A new Media resource uses **On-Demand**. Other resource types start as **Always**. You can change the mode for each resource.

- **On-Demand** sends only the name and description with each request. The agent reads the file when it needs it.
- **Always** sends the file text with every request.

A Media resource set to **On-Demand** requires a description. The description is all the AI sees when it decides whether to read the file.

The **Size** row in the resource options shows how much text the AI gets, in words. When you set a resource to **Always** and the text is over the limit, a warning appears under **Injection Mode**. The AI gets the start of the text and reads the rest when it needs it.

| Size row                           | Meaning                                                  |
| ---------------------------------- | -------------------------------------------------------- |
| Pick a file to see its size        | No media item is selected                                |
| About N words                      | The amount of text the AI gets                           |
| No text found                      | The file has no text, for example a scanned PDF          |
| Can't read text from this file     | The file type has no reader                              |
| You can't read this file           | Your user account has no read access to the media item  |
| Too large to read (over 50 MB)     | The file is over the file size limit                     |
| Size unknown                       | The size check failed. You can still add the resource   |

#### Limits for Large Files

The limits for resources are settings in `appsettings.json`. The defaults are:

| Setting                                      | Default   | Description                                                                         |
| -------------------------------------------- | --------- | ----------------------------------------------------------------------------------- |
| `Umbraco:AI:Contexts:InjectedResourceMaxCharacters` | `20000`   | The most characters of one resource sent with every request. A value of `0` or less removes the limit. |
| `Umbraco:AI:Contexts:FetchPageCharacters`    | `20000`   | The characters the agent gets in one read of a long resource                        |
| `Umbraco:AI:Contexts:FetchPageMaxCharacters` | `50000`   | The most characters the agent gets in one read, however many it asks for            |
| `Umbraco:AI:MediaText:MaxFileSizeBytes`      | `52428800` | The largest file the AI reads (50 MB)                                              |
| `Umbraco:AI:MediaText:MaxStoredCharacters`   | `2000000` | The most characters of text stored for one file                                     |

An **Always** resource over `InjectedResourceMaxCharacters` is cut at the last line break before the limit. A note tells the agent how to read on. This applies to every resource type, not only Media.

The agent reads a long resource in pages with the `get_context_resource` tool. Each page ends at a line break. The result includes the offset for the next page.

![Brand Voice context detail showing resources and settings](../.gitbook/assets/backoffice-manage-contexts.png)

## Editing a Context

1. Select the context from the list.
2. Modify fields as needed.
3. Add, edit, or remove resources.
4. Click **Save**.

{% hint style="info" %}
Every save creates a new version. You can view and rollback to previous versions.
{% endhint %}

## Deleting a Context

1. Select the context from the list.
2. Click **Delete** in the toolbar.
3. Confirm the deletion.

{% hint style="warning" %}
Deleting a context also removes all version history. Consider whether any prompts or agents reference this context before deletion.
{% endhint %}

## Example: Brand Voice Context

A typical brand voice context might include:

**Name**: Brand Voice Guidelines

**Resources**:

1. **Tone of Voice** (Always)

    ```
    Our brand voice is:
    - Friendly and approachable
    - Professional but not stuffy
    - Clear and jargon-free
    - Empowering and positive
    ```

2. **Writing Style** (Always)

    ```
    Writing guidelines:
    - Use active voice
    - Keep sentences short
    - Address the reader as "you"
    - Avoid technical jargon
    ```

3. **Terminology** (Always)
    ```
    Preferred terms:
    - Use "customers" not "users"
    - Use "help" not "assist"
    - Use "simple" not "easy"
    ```

## Using Contexts

Contexts are used by:

- **Prompts** - Associate contexts to inject guidelines (requires Prompt add-on).
- **Agents** - Include context in agent instructions (requires Agent add-on).
- **Profiles** - System prompts can reference context content.

### Associating with a Prompt

When editing a prompt (requires Prompt add-on):

1. Expand the **Contexts** section.
2. Click **Add Context**.
3. Select the context(s) to include.
4. Save the prompt.

## Version History

See [Version History](version-history.md) for information on viewing and restoring previous versions.

## Related

- [Contexts Concept](../concepts/contexts.md) - Understanding contexts
- [Version History](version-history.md) - Tracking changes
