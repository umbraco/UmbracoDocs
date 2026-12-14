---
description: Deploy any Umbraco MCP server — pre-built or your own — to your own Cloudflare account, step by step.
---

# Self-Hosted Quick Start

This guide deploys an Umbraco MCP server to your own Cloudflare account and connects it to your Umbraco site. It works for any Umbraco MCP Worker, including a custom server you've built yourself. The pre-built servers are the CMS Editor, CMS Developer, Automate, Engage, and Forms MCP servers.

It uses the CMS Editor MCP as the running example.

{% hint style="info" %}
Deploying a different Umbraco MCP server? Clone its repository in step 1, and use a different `ClientId` in steps 3 and 5:

* CMS Developer MCP: [`umbraco/Umbraco-CMS-MCP-Dev`](https://github.com/umbraco/Umbraco-CMS-MCP-Dev)
* Automate MCP: [`umbraco/Umbraco-Automate-MCP-Dev`](https://github.com/umbraco/Umbraco-Automate-MCP-Dev)
* Engage MCP: [`umbraco/Umbraco-Engage-MCP-Dev`](https://github.com/umbraco/Umbraco-Engage-MCP-Dev)
* Forms MCP: [`umbraco/Umbraco-Forms-MCP-Dev`](https://github.com/umbraco/Umbraco-Forms-MCP-Dev)

The Automate, Engage, and Forms MCP servers also need their product installed on your Umbraco site.

Deploying your own custom MCP server? Clone your own repository in step 1 instead. Everything else here still applies.
{% endhint %}

## Prerequisites

* Node.js 22+
* A [Cloudflare account](https://dash.cloudflare.com/sign-up)
* The [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/install-and-update/), logged in (`npx wrangler login`)
* Admin access to your Umbraco project's source code (Umbraco 17.3+, for `SecuritySettings.GetUserAllowConcurrentLogins`)

## 1. Get the Source

Clone the Editor MCP repository and install its dependencies. Deploying a different server? Clone that repository instead — see the hint above.

```bash
git clone https://github.com/umbraco/Umbraco-CMS-MCP-Editor.git
cd Umbraco-CMS-MCP-Editor
npm install
```

## 2. Create a KV Namespace

The Worker stores OAuth tokens in a Cloudflare KV namespace:

```bash
npx wrangler kv namespace create OAUTH_KV
```

Copy the returned namespace ID into `wrangler.toml`:

```toml
[[kv_namespaces]]
binding = "OAUTH_KV"
id = "YOUR_KV_NAMESPACE_ID"
```

{% hint style="warning" %}
Only replace `YOUR_KV_NAMESPACE_ID`. Leave `binding = "OAUTH_KV"` exactly as it is — the Worker code reads this KV namespace as `env.OAUTH_KV`, so renaming the binding breaks token storage.
{% endhint %}

## 3. Set Secrets

```bash
npx wrangler secret put UMBRACO_BASE_URL
# e.g. https://my-umbraco.example.com

npx wrangler secret put UMBRACO_OAUTH_CLIENT_ID
# Pick any value, e.g. umbraco-cms-editor-mcp-hosted — you'll reuse it in step 5

npx wrangler secret put COOKIE_ENCRYPTION_KEY
# Generate with: openssl rand -hex 32
```

{% hint style="info" %}
No client secret is needed. The OAuth client registered by `Umbraco.Mcp.HostedAuth` in step 5 is a **public** client using PKCE.
{% endhint %}

{% hint style="info" %}
This guide connects one Worker to one Umbraco site (`UMBRACO_BASE_URL` above). Want one Worker to serve multiple Umbraco instances instead? See [Multi-Site Deployments](../custom-mcp-server/hosted-mcp/deployment/multi-site.md).
{% endhint %}

## 4. Deploy

```bash
npx wrangler deploy
```

Note the Worker's URL from the deploy output, for example `https://my-umbraco-mcp.<your-subdomain>.workers.dev`.

## 5. Wire It Into Umbraco

Install [`Umbraco.Mcp.HostedAuth`](https://www.nuget.org/packages/Umbraco.Mcp.HostedAuth) in your Umbraco project. The package is versioned to match your Umbraco major, so pin it to the `17.x` line:

```bash
dotnet add package Umbraco.Mcp.HostedAuth --version "17.*"
```

List the Worker under `HostedMcp:Clients` in `appsettings.json`:

```jsonc
{
  "HostedMcp": {
    "Clients": [
      {
        "ClientId": "umbraco-cms-editor-mcp-hosted", // must match step 3
        "Origins": [ "https://my-umbraco-mcp.<your-subdomain>.workers.dev" ]
      }
    ]
  }
}
```

Restart Umbraco. The package detects there's no `umbraco-cloud.json` file and resolves to **self-hosted mode** automatically. It registers the OAuth client on startup — no `Mode` setting needed unless you want to force it explicitly.

## 6. Verify the Connection

1. Visit your Worker's URL in a browser — you should see the landing page.
2. Connect an MCP client using that URL — see the [Setup Guides](../connect-to-an-mcp-server/hosted-mcp-setup/README.md#setup-guides).
3. The client should trigger the OAuth flow: consent screen, then Umbraco login, then connected.

## Beyond the Quick Start

This guide covers the imperative `wrangler` path to a single environment. For a custom domain, multiple environments, tool filtering, or a repeatable Infrastructure as Code setup, see:

* [Deployment](../custom-mcp-server/hosted-mcp/deployment/README.md) — custom domains, environment-specific config, monitoring.
* [Infrastructure as Code](../custom-mcp-server/hosted-mcp/deployment/infrastructure-as-code.md) — provision with OpenTofu or Terraform.

These guides describe building a custom MCP server from the SDK, but the same Worker mechanics — KV, secrets, deployment — apply here too.

## Troubleshooting

See [Hosted MCP Troubleshooting](../custom-mcp-server/hosted-mcp/troubleshooting.md) for common connection and deployment errors.
