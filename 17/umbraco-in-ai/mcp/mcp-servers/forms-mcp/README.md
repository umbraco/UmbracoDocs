---
description: Get started with the Umbraco Forms Model Context Protocol (MCP).
---

# Forms MCP Server

The Forms [MCP Server](../../../concepts/model-context-protocol.md#mcp-servers) connects AI tools with Umbraco Forms. It gives large language models (LLMs) access to Forms' authoring, data, and reporting capabilities. This includes building and editing forms, managing data sources and prevalue sources, working with submitted entries, and querying submission analytics.

Like the [CMS Developer MCP Server](../cms-developer-mcp/README.md), this MCP Server acts as a secure gateway between your Umbraco installation and MCP-compatible AI environments. These include Claude (Desktop or Code), Cursor, and GitHub Copilot. The server talks directly to the Umbraco Forms Management API, the same API layer that powers the Forms section of the backoffice.

{% hint style="info" %}
The Forms MCP Server automatically chains to the [CMS Developer MCP Server](../cms-developer-mcp/README.md), proxying its tools with a `cms--` prefix.

This gives your AI agent access to both Forms and CMS capabilities in a single session. Chaining is useful when you work with forms and content together, such as adding a new form to a content page.

See [Configuration Options](configuration.md#cms-mcp-server-chaining) to learn more, or to disable it.
{% endhint %}

## Requirements

* An Umbraco 17 installation with **Umbraco Forms** 17 installed

For a hosted connection, you also need:

* `Umbraco.Mcp.HostedAuth` 17.2.0 or later installed on the site. See [Set Up a Hosted MCP Server](../../setup-a-hosted-mcp-server/README.md).
* A backoffice user account with access to the **Forms** section, and to **Content** (or other sections) if you plan to use the chained CMS tools

For a local connection, you also need:

* An [API User](https://docs.umbraco.com/umbraco-cms/fundamentals/data/users/api-users) with access to the **Forms** section, and to **Content** (or other sections) if you plan to use the chained CMS tools
* `Node.js` 22 (22.23.4 or later), 24 (24.22.1 or later), or 26.12.1 or later. Earlier releases have a known [security vulnerability](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases).

### Umbraco Forms Version Support

The Forms MCP Server has a separate release line for each Umbraco major version. Install the package that matches the Umbraco version of your site:

| Umbraco | Umbraco Forms | Package |
| --- | --- | --- |
| 17 | 17.x | `@umbraco-forms/mcp@lts-17` |
| 18 | 18.x | `@umbraco-forms/mcp` |

A hosted connection has no package to install. The Umbraco major version is part of the [MCP URL](../../connect-to-an-mcp-server/hosted-mcp-setup/README.md#finding-your-mcp-url).

The package was previously published as `@umbraco-forms/mcp-dev`. If your MCP client configuration still uses the old name, change it to the package in the table.

The Umbraco 17 line is published under the `lts-17` tag. The `latest` tag points to the Umbraco 18 line.

When the server starts, it checks the Umbraco version of the connected instance. If the major version does not match, the first tool call returns a warning instead of running. See [Configuration Options](configuration.md#version-check) for details.

All Umbraco Forms 17.x releases are supported. Some Management API endpoints were added in later 17.x minor releases. On an older release, the tools that depend on those endpoints return an error that names the version they need. All other tools work as normal.

| Tools | Minimum Umbraco Forms version |
| --- | --- |
| `get-form-tree-ancestors`, `get-data-source-ancestors`, `get-prevalue-source-ancestors` | 17.1 |
| `search-forms`, `get-forms-are-referenced`, `get-form-referenced-by`, `get-form-referenced-descendants` | 17.2 |
| `list-forms`, and the six `query-analytics-*` tools | 17.3 |
| `get-prevalue-source-text-file` | 17.4 |
| `get-member-linkable-properties`, `get-member-form-summaries` | 17.5 |

On releases before 17.3, use `list-all-forms` instead of `list-forms`.

## Intended audience

Like the CMS Developer MCP Server, this MCP Server is designed to be used by Umbraco developers. It focuses on developer-oriented tasks and productivity enhancements around Umbraco Forms rather than general end-user workflows.

Example use cases:

* **Building forms from a description** - Describe a form in plain language and let an LLM create it. This works for anything from a contact form to a multi-page design with conditions and workflows.
* **Reviewing and reporting on submissions** - Search submitted entries, summarize submission trends, and find workflows that failed.
* **Managing data sources and prevalue sources** - Set up the sources that populate form fields, and preview the values they return.
* **Testing forms end to end** - Use the Delivery API tools to submit test entries, then check the resulting records and workflow runs.
* **Combining Forms and CMS context** - Use the chained `cms--` tools to look up or update content, media, and members while you work on forms.
* **Integrating into modern development workflows** - Use the Forms MCP Server alongside other MCP servers such as Playwright MCP or GitHub MCP.

**Not recommended for non-developers**

As with the CMS Developer MCP Server, this server exposes powerful, direct access to the Forms Management API. Incorrect commands could unintentionally delete forms, change workflows, or alter submitted entries.

## Getting started

You can connect to the Forms MCP Server as a hosted service, or run it locally.

### Hosted Setup

A hosted connection runs the Forms MCP Server as a remote service. You sign in with your own Umbraco backoffice account, and the tools act with your permissions.

1. Enable hosted MCP on your site. Follow the [Umbraco Cloud Quick Start](../../setup-a-hosted-mcp-server/cloud-quickstart.md) or the [Self-Hosted Quick Start](../../setup-a-hosted-mcp-server/self-hosted-quickstart.md).
2. Connect your AI client to the Forms MCP URL. For an Umbraco Cloud project, the URL is `https://forms.17.mcp.umbraco.ai/at/{alias}.{region}/mcp`. See [Hosted MCP Setup](../../connect-to-an-mcp-server/hosted-mcp-setup/README.md) for the client setup guides.

Umbraco Forms has its own permissions, such as **Manage Forms** and **View Entries**. Check that your user account has the Forms permissions your tasks need.

The chained `cms--` tools use the same sign-in, so you don't need a separate connection to the CMS Developer MCP Server.

### Local Setup

A local setup runs the Forms MCP Server as a Node.js process on your machine, connected through an API user.

#### Umbraco Setup

Before connecting the MCP Server, create an [API User](https://docs.umbraco.com/umbraco-cms/fundamentals/data/users/api-users) in Umbraco. Grant this user access to the **Forms** section, plus any additional sections (such as **Content**) reached through the chained CMS tools.

Umbraco Forms also has its own permissions, such as **Manage Forms** and **View Entries**. Check that the API user has the Forms permissions your tasks need. For more information, see the [Security](https://docs.umbraco.com/umbraco-forms/developer/security) article in the Umbraco Forms documentation.

{% hint style="warning" %}
Only use a dedicated API user for MCP connections. Do not share or reuse credentials from an existing backoffice user.
{% endhint %}

#### Host Setup

Each MCP-compatible host application has its own setup process. See the [Local MCP Setup](../../connect-to-an-mcp-server/local-mcp-setup/README.md) guides for the main developer environments: Claude Desktop, Claude Code, Cursor, GitHub Copilot, and OpenAI Codex.

The same setup pattern applies here, using the Forms server's package instead of the CMS one:

{% code title=".mcp.json" %}

```json
{
  "mcpServers": {
    "umbraco-forms": {
      "command": "npx",
      "args": ["-y", "@umbraco-forms/mcp@lts-17"],
      "env": {
        "NODE_TLS_REJECT_UNAUTHORIZED": "0",
        "UMBRACO_CLIENT_ID": "your-api-user-id",
        "UMBRACO_CLIENT_SECRET": "your-api-secret",
        "UMBRACO_BASE_URL": "https://localhost:{port}"
      }
    }
  }
}
```

{% endcode %}

{% hint style="warning" %}
`NODE_TLS_REJECT_UNAUTHORIZED` set to `0` lets the MCP server accept the self-signed certificate of a local Umbraco. The setting turns off certificate verification for the whole process. Only use it when `UMBRACO_BASE_URL` is `localhost`, `127.0.0.1` or `[::1]`. With any other base URL, the server refuses to start, so remove the setting for a remote site. See [TLS Certificates](../../connect-to-an-mcp-server/local-mcp-setup/tls-certificates.md) for the reasons, and how to keep verification on with `NODE_EXTRA_CA_CERTS`.
{% endhint %}

Restart your MCP client after saving the configuration.

#### Verify the Connection

You can check the server without connecting an MCP client. The following commands list the available tools and show the resolved configuration, with secrets masked:

```bash
npx -y @umbraco-forms/mcp@lts-17 --list-tools
npx -y @umbraco-forms/mcp@lts-17 --debug-config
```

Both commands print their output and exit without starting the MCP Server. For all introspection commands, see the [CLI Reference](../../custom-mcp-server/sdk/cli.md).

### Choosing Your Tools

Your first step after setup should be deciding which tools you want to enable. Tools are grouped into collections, and collections into modes, for easier management and isolation. See [Available Tools](available-tools.md) to learn more.

Choosing the right tools improves how efficiently the AI communicates with Umbraco Forms, making each conversation faster and more context-aware. Learn more about [Context Engineering](../../../concepts/context-engineering.md).

For advanced configuration options and environment variable settings, see the [Configuration guide](configuration.md).

#### Personal Data in Submitted Entries

{% hint style="warning" %}
Submitted entries often contain personal data. Any entry that the AI agent reads is sent to the AI tool as part of the conversation.
{% endhint %}

## Working with the MCP Server

Once your MCP Server is configured and connected, explore these guides to get the most out of your setup:

* [Available Tools](available-tools.md) - Complete reference of all available tool collections and the tools within them.
* [Configuration Options](configuration.md) - Modes, slices, the Forms Delivery API, and CMS MCP server chaining.
* [Excluded Tools](excluded-tools.md) - Endpoints intentionally not exposed as tools, and why.
