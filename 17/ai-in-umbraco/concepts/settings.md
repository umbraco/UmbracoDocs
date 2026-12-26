---
description: >-
    Global AI settings configure default profiles and system-wide behavior.
---

# Settings

AI Settings provide a central place to configure system-wide defaults for Umbraco.AI. These settings are stored in the database and managed through the backoffice or programmatically.

## What Settings Store

| Property                    | Description                                                            |
| --------------------------- | ---------------------------------------------------------------------- |
| `Id`                        | Fixed identifier (always the same GUID)                                |
| `DefaultChatProfileId`           | The profile used when no profile is specified for chat operations           |
| `DefaultEmbeddingProfileId`      | The profile used when no profile is specified for embedding operations      |
| `DefaultSpeechToTextProfileId`   | The profile used when no profile is specified for speech-to-text operations |
| `DefaultImageGenerationProfileId` | The profile used when no profile is specified for image generation (experimental) |
| `ClassifierChatProfileId`        | Optional profile for internal classification tasks (e.g., agent routing). Falls back to default chat profile |
| `DefaultDecisionProfileId`       | The profile used when no profile is specified for decisions (experimental). Also used by Auto agent mode when Decision is enabled |
| `DisclosureNoticeMode`           | How the backoffice shows the notice that tells users a response is AI-generated: `Always` (default), `Dismissible`, or `Off` |
| `PersonalContextEnabled`         | Whether prompts and agents can load a user's [personal context](personal-context.md). Defaults to `true` |
| `AdditionalValues`               | Values of settings that add-ons register, keyed by setting key. See [Add-on Settings](../extending/settings/README.md) |

{% hint style="info" %}
Settings are a singleton entity - there is only one settings record for the entire application.
{% endhint %}

## Configuring Default Profiles

The recommended way to configure default profiles is through the backoffice. See [Managing Settings](../backoffice/managing-settings.md) for step-by-step instructions.

## Using Settings in Code

### Getting Current Settings

{% code title="Example.cs" %}

```csharp
public class SettingsExample
{
    private readonly IAISettingsService _settingsService;

    public SettingsExample(IAISettingsService settingsService)
    {
        _settingsService = settingsService;
    }

    public async Task<AISettings> GetCurrentSettings()
    {
        return await _settingsService.GetSettingsAsync();
    }
}
```

{% endcode %}

### Updating Settings

{% code title="Example.cs" %}

```csharp
public async Task UpdateDefaultProfile(Guid chatProfileId)
{
    var settings = await _settingsService.GetSettingsAsync();
    settings.DefaultChatProfileId = chatProfileId;
    await _settingsService.SaveSettingsAsync(settings);
}
```

{% endcode %}

## How Default Profiles Work

When you call an AI service without specifying a profile:

1. The service checks for a default profile in AI Settings (database).
2. If not found, an exception is thrown.

{% code title="Example.cs" %}

```csharp
// Uses the default chat profile from Settings
var response = await _chatService.GetChatResponseAsync(
    chat => chat.WithAlias("content-chat"),
    messages);

// Explicitly specifies a profile (overrides default)
var response = await _chatService.GetChatResponseAsync(
    chat => chat.WithAlias("content-chat").WithProfile(profileId),
    messages);
```

{% endcode %}

## Classifier Chat Profile

The classifier chat profile is an optional setting that allows you to designate a cheaper or faster model for internal classification tasks. Currently, this is used by the "Auto" agent mode in both Contextual Copilot and Copilot Workspace. It classifies user prompts and routes them to the best available agent.

### Fallback Chain

When the classifier profile is requested:

1. **Database settings** — `ClassifierChatProfileId` (configured in backoffice)
2. **Configuration file** — `ClassifierChatProfileAlias` in `appsettings.json`
3. **Default chat profile** — Falls back to the standard default chat profile

The fallback chain means you only need to configure the classifier profile if you want to use a different (typically cheaper) model for classification. If not set, the default chat profile is used automatically.

### Decision-Based Routing

When the experimental [Decision](../using-the-api/decision/README.md) capability is enabled and a default Decision profile is set, Auto mode asks the Decision profile to pick the agent first. The classifier chat profile is only used when that is not possible. See [Auto Mode](../add-ons/agent-copilot/copilot.md#auto-mode-and-agent-routing).

## AI Disclosure Notice

`DisclosureNoticeMode` controls the "Responses are AI-generated and may be inaccurate." notice shown in the Contextual Copilot and Copilot Workspace chat, and in the prompt preview. It uses the `AIDisclosureNoticeMode` enum:

| Value         | Behavior                                                                            |
| ------------- | ----------------------------------------------------------------------------------- |
| `Always`      | The notice is always shown (default). Missing or unknown values also fall back to this. |
| `Dismissible` | The notice can be dismissed. Each location (chat, prompt) is dismissed separately, per browser. |
| `Off`         | The notice is never shown.                                                          |

Unlike the profile settings, this setting has no `appsettings.json` fallback. When deploying with [Umbraco Deploy](../add-ons/deploy/README.md), the mode travels with the settings. Artifacts created before this setting existed keep the target environment's value.

See [Managing Settings](../backoffice/managing-settings.md#ai-disclosure-notice) for how each option behaves in the backoffice.

## Personal Context

{% hint style="info" %}
The `PersonalContextEnabled` setting is available from Umbraco.AI 17.11.0.
{% endhint %}

`PersonalContextEnabled` is the site switch for [personal context](personal-context.md). When it is `false`, no run loads personal context. Stored contexts and resources are kept. Like `DisclosureNoticeMode`, the setting has no `appsettings.json` fallback.

## Add-on Settings

Add-ons can register their own settings. Umbraco stores the values in `AdditionalValues` on `AISettings`. For example, the Agent package registers `Agent.Memory.Enabled` and `Agent.Memory.PersonalMemory` for [Agent Memory](../add-ons/agent/memory.md).

Read a value in code with `IAISettingsService.GetSettingValueAsync<T>()`. To register a setting, see [Add-on Settings](../extending/settings/README.md).

[Umbraco Deploy](../add-ons/deploy/README.md) carries `PersonalContextEnabled` and every registered add-on setting with AI Settings.

## Configuration File Fallback

For advanced scenarios like Continuous Integration/Continuous Deployment (CI/CD) pipelines or infrastructure-as-code, you can configure defaults via `appsettings.json`:

{% code title="appsettings.json" %}

```json
{
    "Umbraco": {
        "AI": {
            "DefaultChatProfileAlias": "content-writer",
            "DefaultEmbeddingProfileAlias": "embeddings",
            "DefaultSpeechToTextProfileAlias": "transcription",
            "DefaultImageGenerationProfileAlias": "hero-images",
            "DefaultDecisionProfileAlias": "moderation",
            "ClassifierChatProfileAlias": "fast-classifier"
        }
    }
}
```

{% endcode %}

{% hint style="warning" %}
Database settings (configured via backoffice) take precedence over configuration file settings. Use configuration files only when you need environment-specific defaults that can't be managed through the backoffice.
{% endhint %}

## Managing Settings

### Via Backoffice

You can configure settings through the backoffice. See [Managing Settings](../backoffice/managing-settings.md) for step-by-step instructions.

### Via Management API

{% code title="Management API endpoints" %}

```http
GET /umbraco/ai/management/api/v1/settings
PUT /umbraco/ai/management/api/v1/settings
GET /umbraco/ai/management/api/v1/settings/disclosure
```

{% endcode %}

See [Settings API](../management-api/settings/README.md) for details.

## Related

- [Profiles](profiles.md) - The profiles that can be set as defaults
- [Managing Settings](../backoffice/managing-settings.md) - Backoffice guide
- [Personal Context](personal-context.md) - What the Personal Context switch controls
- [Add-on Settings](../extending/settings/README.md) - Register your own settings
