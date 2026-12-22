---
description: >-
    Add your own settings to the AI Settings screen so that they are saved, read in code, and deployed with AI Settings.
---

# Add-on Settings

An add-on can register its own settings. Umbraco stores them with AI Settings, serves them from the settings API, and deploys them with the rest of AI Settings. A setting can also show as a box on the **AI** > **Settings** screen. The screen's one **Save** button saves it.

{% hint style="info" %}
Add-on settings are available from Umbraco.AI 18.11.0.
{% endhint %}

The Agent package uses this for its `Agent.Memory.Enabled` and `Agent.Memory.PersonalMemory` settings. See [Agent Memory](../../add-ons/agent/memory.md).

## Register a Setting

Implement `IAISettingsProvider` and return one `AISettingDefinition` for each setting.

{% code title="MySettings.cs" %}

```csharp
using Umbraco.AI.Core.Settings;

public class MySettings : IAISettingsProvider
{
    public const string EnabledKey = "MyPackage.Feature.Enabled";

    public IEnumerable<AISettingDefinition> GetDefinitions()
        =>
        [
            new AISettingDefinition(EnabledKey, typeof(bool), true)
        ];
}
```

{% endcode %}

| Parameter      | Description                                                              |
| -------------- | ------------------------------------------------------------------------ |
| `key`          | A key that is unique across packages. Prefix it with your package name.  |
| `type`         | The type of the value, such as `bool` or an enum.                        |
| `defaultValue` | The value used when nothing is saved. It must match `type`.              |

Register the provider in a composer:

{% code title="MyComposer.cs" %}

```csharp
using Umbraco.AI.Extensions;
using Umbraco.Cms.Core.Composing;
using Umbraco.Cms.Core.DependencyInjection;

public class MyComposer : IComposer
{
    public void Compose(IUmbracoBuilder builder)
        => builder.AISettingsProviders().Add<MySettings>();
}
```

{% endcode %}

The order of providers doesn't matter.

## Read a Setting in Code

Inject `IAISettingsService` and call `GetSettingValueAsync<T>()`. The method returns the saved value, or the default when nothing is saved.

{% code title="MyService.cs" %}

```csharp
using Umbraco.AI.Core.Settings;

public class MyService(IAISettingsService settingsService)
{
    public async Task<bool> IsEnabledAsync(CancellationToken cancellationToken)
        => await settingsService.GetSettingValueAsync<bool>(MySettings.EnabledKey, cancellationToken);
}
```

{% endcode %}

`GetSettingValueAsync<T>()` throws a `KeyNotFoundException` when no provider registers the key.

## Save and Serve Values

The settings Management API returns every registered value in `additional`, an object keyed by setting key. The `GET` request returns registered keys only. A value left behind by an uninstalled add-on is never returned.

On a `PUT` request, an unknown key or a value of the wrong type returns a 400 response. Stored values for keys that nobody registers are left alone.

In code, the values are `AISettings.AdditionalValues`. See the [`AISettings`](../../reference/models/ai-settings.md) reference.

## Show a Setting on the Settings Screen

Register a `uaiSettingsPanel` extension to add a box to the **AI** > **Settings** screen. Umbraco shows panels after the built-in boxes, ordered by `weight`. The `headline` is the title of the box.

{% code title="umbraco-package.json" %}

```json
{
    "type": "uaiSettingsPanel",
    "alias": "MyPackage.SettingsPanel",
    "name": "My Package Settings Panel",
    "weight": 100,
    "element": "/App_Plugins/MyPackage/my-settings-panel.element.js",
    "meta": { "headline": "My Package" }
}
```

{% endcode %}

The panel element consumes `UAI_SETTINGS_WORKSPACE_CONTEXT` from `@umbraco-ai/core`. It reads and writes its values with `getAdditionalValue()` and `setAdditionalValue()`.

{% code title="my-settings-panel.element.ts" %}

```typescript
import { customElement, html, state } from "@umbraco-cms/backoffice/external/lit";
import { UmbLitElement } from "@umbraco-cms/backoffice/lit-element";
import { UAI_SETTINGS_WORKSPACE_CONTEXT } from "@umbraco-ai/core";

const ENABLED_KEY = "MyPackage.Feature.Enabled";

@customElement("my-settings-panel")
export class MySettingsPanelElement extends UmbLitElement {
    #context?: typeof UAI_SETTINGS_WORKSPACE_CONTEXT.TYPE;

    @state() private _enabled = true;

    constructor() {
        super();
        this.consumeContext(UAI_SETTINGS_WORKSPACE_CONTEXT, (context) => {
            if (!context) return;
            this.#context = context;
            this.observe(context.model, () => {
                this._enabled = context.getAdditionalValue<boolean>(ENABLED_KEY) ?? true;
            });
        });
    }

    #onChange(e: Event) {
        const checked = (e.target as HTMLElement & { checked?: boolean }).checked ?? true;
        this.#context?.setAdditionalValue(ENABLED_KEY, checked);
    }

    override render() {
        return html`
            <umb-property-layout label="Enable the feature">
                <uui-toggle slot="editor" .checked=${this._enabled} @change=${this.#onChange}></uui-toggle>
            </umb-property-layout>
        `;
    }
}

export default MySettingsPanelElement;
```

{% endcode %}

Re-read the values whenever `context.model` changes, because the additional values live inside the model.

## Deploy

[Umbraco Deploy](../../add-ons/deploy/README.md) carries every registered add-on setting with AI Settings. On import:

* A setting that the target hasn't registered is skipped.
* A value of the wrong type is skipped.
* A setting that the artifact has no value for keeps the target's value.

The rest of the settings still import. See [Deploying Entities](../../add-ons/deploy/deploying-entities.md#settings).

## Related

* [Settings Concept](../../concepts/settings.md) - What AI Settings store
* [IAISettingsService](../../reference/services/ai-settings-service.md) - Settings service reference
* [Managing Settings](../../backoffice/managing-settings.md) - The settings screen
