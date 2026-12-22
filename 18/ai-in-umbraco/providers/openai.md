---
description: >-
  Configure OpenAI as an AI provider for chat, embedding, speech-to-text,
  image generation, and decision capabilities.
---

# OpenAI

OpenAI provides access to GPT, text-embedding, and image models, supporting Chat, Embedding, Speech-to-Text, Image Generation, and Decision capabilities. Image Generation and Decision are experimental. See [Enabling image generation](../using-the-api/image-generation/README.md#enabling-image-generation) and [Enabling Decision](../using-the-api/decision/README.md#enabling-decision).

## Installation

{% code title="Package Manager Console" %}
```powershell
Install-Package Umbraco.AI.OpenAI
```
{% endcode %}

Or via .NET CLI:

{% code title="Terminal" %}
```bash
dotnet add package Umbraco.AI.OpenAI
```
{% endcode %}

## Connection Settings

| Setting         | Required | Description                                                                 |
| --------------- | -------- | --------------------------------------------------------------------------- |
| API Key         | Yes      | Your OpenAI API key from [platform.openai.com](https://platform.openai.com) |
| Organization ID | No       | Optional organization identifier for usage tracking                         |
| Endpoint        | No       | Custom endpoint URL (defaults to `https://api.openai.com/v1`)               |

### Getting an API Key

1. Sign up at [platform.openai.com](https://platform.openai.com)
2. Navigate to **API keys** in the sidebar
3. Click **Create new secret key**
4. Copy the key (it won't be shown again)

{% hint style="warning" %}
Keep your API key secure. Never commit it to source control or expose it in client-side code.
{% endhint %}

### Azure OpenAI

OpenAI models are also available through Azure OpenAI Service. To use Azure:

1. Set the **Endpoint** to your Azure OpenAI resource URL: `https://{resource-name}.openai.azure.com/`
2. Use your Azure API key instead of an OpenAI key
3. Model names may differ (deployment names vs model names)

{% hint style="info" %}
Azure OpenAI provides data residency, enterprise compliance, and integration with Azure security features.
{% endhint %}

![OpenAI connection detail showing API Key and Organization fields](../.gitbook/assets/openai-create-connection.png)

## Decision

{% hint style="warning" %}
Decision is **experimental** and disabled by default. See [Enabling Decision](../using-the-api/decision/README.md#enabling-decision).
{% endhint %}

The OpenAI provider registers a Decision capability. It lists the `gpt-6-luna` models that your account can use, and `gpt-6-luna` is the default model. The capability answers yes/no, pick-one, and score questions, and accepts more than one question per request.

Unlike [TypeSafe AI](typesafe.md), OpenAI takes images as well as text. Put the images on the request's `Contents`. See [Images](../using-the-api/decision/README.md#images).

## Related

* [Providers Overview](providers.md)
* [Managing Connections](../backoffice/managing-connections.md)
* [Image Generation API](../using-the-api/image-generation/README.md) - Generate images with OpenAI
* [Decision](../using-the-api/decision/README.md) - Ask typed questions, including about images
