---
description: >-
    Model representing global AI settings.
---

# AISettings

Represents the global AI configuration settings, including default profiles.

## Namespace

```csharp
using Umbraco.AI.Core.Settings;
```

## Definition

{% code title="AISettings" %}

```csharp
public class AISettings : IAIAuditableEntity
{
    // Fixed settings ID (singleton)
    public static Guid SettingsId = new("672BF83C-97E0-4D04-9D33-23FC2E5EBE42");

    public Guid Id => SettingsId;

    [AISetting]
    public Guid? DefaultChatProfileId { get; set; }

    [AISetting]
    public Guid? DefaultEmbeddingProfileId { get; set; }

    [AISetting]
    public Guid? DefaultSpeechToTextProfileId { get; set; }

    [AISetting]
    public Guid? ClassifierChatProfileId { get; set; }

    [AISetting]
    public AIDisclosureNoticeMode DisclosureNoticeMode { get; set; } = AIDisclosureNoticeMode.Always;

    [AISetting]
    public bool PersonalContextEnabled { get; set; } = true;

    public IDictionary<string, object?> AdditionalValues { get; set; } = new Dictionary<string, object?>();

    // Audit properties
    public DateTime DateCreated { get; internal set; }
    public DateTime DateModified { get; internal set; }
    public Guid? CreatedByUserId { get; internal set; }
    public Guid? ModifiedByUserId { get; internal set; }
}
```

{% endcode %}

## Properties

| Property                    | Type       | Description                              |
| --------------------------- | ---------- | ---------------------------------------- |
| `Id`                        | `Guid`     | Fixed identifier (always the same value) |
| `DefaultChatProfileId`      | `Guid?`    | Default profile for chat operations      |
| `DefaultEmbeddingProfileId`    | `Guid?`    | Default profile for embedding operations      |
| `DefaultSpeechToTextProfileId` | `Guid?`    | Default profile for speech-to-text operations |
| `ClassifierChatProfileId`      | `Guid?`    | Optional profile for classification tasks (falls back to default chat) |
| `DisclosureNoticeMode`         | `AIDisclosureNoticeMode` | How the AI-generated notice is shown: `Always` (default), `Dismissible`, or `Off` |
| `PersonalContextEnabled`       | `bool`   | Whether prompts and agents can load a user's personal context. Defaults to `true` |
| `AdditionalValues`             | `IDictionary<string, object?>` | Values of add-on settings, keyed by the key their `AISettingDefinition` registers |
| `DateCreated`               | `DateTime` | When settings were first created         |
| `DateModified`              | `DateTime` | When settings were last modified         |
| `CreatedByUserId`           | `Guid?`    | User who created                         |
| `ModifiedByUserId`          | `Guid?`    | User who last modified                   |

## Notes

- Settings use a singleton pattern with a fixed ID
- The `[AISetting]` attribute marks properties that are persisted to the database
- Settings are not versionable
- Reads of `AdditionalValues` return registered keys only. Saves change the keys present and leave other stored settings alone

## Example

{% code title="Example" %}

```csharp
// Get current settings
var settings = await _settingsService.GetSettingsAsync();

// Update default profiles
settings.DefaultChatProfileId = chatProfileId;
settings.DefaultEmbeddingProfileId = embeddingProfileId;

// Save
await _settingsService.SaveSettingsAsync(settings);
```

{% endcode %}

## Related

- [IAISettingsService](../services/ai-settings-service.md) - Settings service
- [Settings Concept](../../concepts/settings.md) - Settings concepts
- [Add-on Settings](../../extending/settings/README.md) - Register your own settings
