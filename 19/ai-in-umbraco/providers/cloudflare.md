---
description: >-
  Configure Cloudflare Workers AI as a provider for Chat and the experimental
  Extraction capability, with optional AI Gateway routing.
---

# Cloudflare

The Cloudflare provider connects Umbraco.AI to Cloudflare Workers AI. It supports two capabilities:

* **Chat** with the Workers AI text generation models on your Cloudflare account.
* **Extraction** with Clairic, a Workers AI model that reads typed values out of text. Extraction is experimental.

You can also route requests through a Cloudflare AI Gateway. Usage, tokens, and cost then show up in the gateway's analytics and logs.

{% hint style="info" %}
The Chat capability and AI Gateway routing are available from Umbraco.AI.Cloudflare 19.1.0.
{% endhint %}

{% hint style="warning" %}
Extraction is **experimental** and disabled by default. Until you enable the `Umbraco:AI:Experimental:Extraction` feature flag, Cloudflare offers only the Chat capability. See [Enabling Extraction](../using-the-api/extraction/README.md#enabling-extraction).
{% endhint %}

## Installation

{% code title="Package Manager Console" %}
```powershell
Install-Package Umbraco.AI.Cloudflare
```
{% endcode %}

Or via .NET CLI:

{% code title="Terminal" %}
```bash
dotnet add package Umbraco.AI.Cloudflare
```
{% endcode %}

To use Extraction, also enable the feature flag in `appsettings.json` and restart the site:

{% code title="appsettings.json" %}
```json
{
    "Umbraco": {
        "AI": {
            "Experimental": {
                "Extraction": true
            }
        }
    }
}
```
{% endcode %}

## Connection Settings

| Setting             | Required | Description |
| ------------------- | -------- | ----------- |
| Account ID          | Yes      | Your Cloudflare account ID. Find it in the Cloudflare dashboard. |
| API Token           | Yes      | A Cloudflare API token with Workers AI permissions. Stored as a sensitive value and masked in the backoffice. |
| Endpoint            | No       | Custom endpoint URL, for example a proxy. Defaults to `https://api.cloudflare.com/client/v4`. |
| AI Gateway ID       | No       | The ID of a Cloudflare AI Gateway. When set, chat and extraction requests go through the gateway. Leave empty to call Workers AI directly. |
| AI Gateway Token    | No       | The gateway's authentication token. Needed only when **Authenticated Gateway** is turned on for the gateway. Stored as a sensitive value and masked in the backoffice. |
| AI Gateway Endpoint | No       | Custom gateway URL, for example a proxy. Defaults to `https://gateway.ai.cloudflare.com/v1`. |

Every setting can reference a configuration value instead of storing it in the database. See [Configuration References](../reference/configuration/ai-options.md#configuration-references).

Only sensitive fields can use a `$Umbraco:AI:Secrets:...` reference. The API Token and the AI Gateway Token are sensitive. The Account ID and the AI Gateway ID are not. For those, use a `$Umbraco:AI:Variables:...` reference or the plain value. A `$Umbraco:AI:Secrets:...` reference in the Account ID is rejected.

{% code title="Connection settings with configuration references" %}
```
Account ID:       $Umbraco:AI:Variables:CloudflareAccountId
API Token:        $Umbraco:AI:Secrets:CloudflareApiToken
AI Gateway ID:    $Umbraco:AI:Variables:CloudflareGatewayId
AI Gateway Token: $Umbraco:AI:Secrets:CloudflareGatewayToken
```
{% endcode %}

{% hint style="warning" %}
Keep your API token and gateway token secure. Never commit them to source control or expose them in client-side code.
{% endhint %}

## Chat

Create a profile with the **Chat** capability and pick a model. The model list shows the Text Generation models available to your Cloudflare account. Names are shown without the `@cf/` prefix, so `@cf/meta/llama-3.3-70b-instruct-fp8-fast` appears as `meta/llama-3.3-70b-instruct-fp8-fast`.

| Default model                              | Description |
| ------------------------------------------ | ----------- |
| `@cf/meta/llama-3.3-70b-instruct-fp8-fast` | Used when the profile does not name a model. |

The model list is cached for one hour for the same endpoint, account, and token. A model that Cloudflare adds during that hour appears after the cache expires.

The provider sends chat requests to the OpenAI-compatible Workers AI route for your account. Chat profiles use the same settings as other Chat providers. See [Chat](../using-the-api/chat/README.md).

Cloudflare bills Workers AI usage to your Cloudflare account. Check Cloudflare's own pricing for the models you use.

## Extraction

| Model                    | Name    | Description                                                |
| ------------------------ | ------- | ---------------------------------------------------------- |
| `@cf/cloudflare/clairic` | Clairic | The only model listed for Extraction, and the default. |

Create a profile with the **Extraction** capability and the **Clairic** model. Extraction profiles have no extra settings.

### How Extraction Requests Are Sent

The provider sends each Extraction request to Cloudflare as one HTTP call, however many fields it holds:

* The request's state is sent as the text to extract from.
* Every field is sent in the same call, keyed by its field ID. The answers come back under the same IDs.
* The reference date, when set, is sent so that relative dates such as "yesterday" resolve correctly.
* When Cloudflare returns a confidence and a probability that the value is not in the text, they are set on the answer.
* Text and list answers include where each value sits in the text. A value that was not found has no span.
* A date and time with a `Z` suffix or a time zone offset, such as `+02:00`, is converted to a UTC `DateTime`.
* Token usage is recorded once for the call.

This means [extracting multiple fields at once](../using-the-api/extraction/README.md#extracting-multiple-fields-at-once) costs a single request to Cloudflare. The provider sets no limit on the number of fields in a request.

## AI Gateway

Cloudflare AI Gateway sits between Umbraco and Workers AI. It records each request, so you can see usage, tokens, and cost in the Cloudflare dashboard. To route requests through a gateway:

1. Create a gateway in the Cloudflare dashboard.
2. Copy the gateway's ID into the **AI Gateway ID** setting of your Cloudflare connection.
3. If the gateway has **Authenticated Gateway** turned on, add its token to the **AI Gateway Token** setting.
4. Save the connection.

With a gateway ID set, chat and extraction requests go to `{AI Gateway Endpoint}/{Account ID}/{AI Gateway ID}/workers-ai`. The gateway token is sent only to the gateway, in the `cf-aig-authorization` header.

Listing models and **Test Connection** are not routed through the gateway. They always call the Cloudflare API at the **Endpoint** setting.

For more about gateways, see the [Cloudflare AI Gateway documentation](https://developers.cloudflare.com/ai-gateway/).

## Test Connection

**Test Connection** lists the Text Generation models on your Cloudflare account. This checks the Account ID and the API Token without running a model:

* A valid account and token pass the test.
* An invalid token, an unknown account, or any other error fails the test.

A successful check is cached for one hour for the same endpoint, account, and token. Repeated tests within that hour do not send a new request. A failed check is not cached.

Test Connection does not check the AI Gateway settings. To check a gateway, send a chat message from a profile that uses the connection. Then look for the request in the gateway's logs.

## Retries

Chat requests are retried up to 3 times, with a growing wait between tries, when Cloudflare is rate limited or briefly unavailable.

When an Extraction request gets a `429` (rate limited) response, the provider retries it up to 2 more times:

* It waits for the time given in the `Retry-After` header, when present.
* Without the header, it waits 1 second, then 2 seconds.
* A single wait is never longer than 30 seconds.

Other Extraction errors are not retried. For example, `401` (invalid token) and `400` (request rejected) fail straight away.

## Related

* [Providers Overview](providers.md)
* [Chat](../using-the-api/chat/README.md)
* [Extraction](../using-the-api/extraction/README.md)
* [Managing Connections](../backoffice/managing-connections.md)
