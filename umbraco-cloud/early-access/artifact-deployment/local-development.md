---
description: >-
  Pull the configuration and secrets of your Umbraco Cloud project to your
  machine with the Umbraco CLI and use them in your local site.
tags:
  - early-access
  - invite-only
---

# Managing Project Configuration and Local Development

With Artifact Deployments, you build and change your Umbraco project locally, then deploy it through your pipeline. Your local site needs the same configuration values and secrets as your Cloud environments, such as the Umbraco Deploy keys.

Umbraco Cloud provisions these values for each environment. You pull them to your machine with the Umbraco CLI. You never generate secrets locally or store them in your source code.

In this article, you learn how to:

* Connect your local project to a Cloud project.
* Pull and update the configuration.
* Use the pulled values in your local site.

## Prerequisites

* An existing Umbraco Cloud project that uses Artifact Deployments.
* The [.NET SDK 10](https://dotnet.microsoft.com/download) or later.
* The Umbraco CLI, installed. For more information, see the [Umbraco CLI article](../umbraco-cli/).
* The project ID and CI/CD API key. Find both in the Cloud Portal under **Deployments** > **Pipelines**.

{% hint style="warning" %}
The CI/CD API key can deploy to every environment of the project. Treat the key as a secret and never store it in your source code.
{% endhint %}

## Where project configuration lives

An Umbraco Cloud project keeps its configuration in different places. Shared settings live in your project files. Secrets come from Umbraco Cloud and stay out of your source code.

| File or source                         | Holds                                                                                                                                                                                    | Part of your source code |
| -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| `appsettings.json`                     | Shared Umbraco CMS settings                                                                                                                                                              | Yes                      |
| User secrets of your web project       | The configuration and secrets pulled from a Cloud environment, such as the Umbraco Deploy settings and Umbraco ID values. They are stored in your user profile, outside your repository. | No                       |
| Umbraco CLI credentials file           | The CI/CD API key you entered with `umbraco cloud configuration connect`. The file is in your user profile, outside your repository.                                                     | No                       |
| Environment variables on Umbraco Cloud | Secrets for each environment, such as Umbraco Deploy keys and Umbraco ID values                                                                                                          | No                       |
| Project Secrets and App Settings       | Secrets and settings you manage yourself, such as third-party API keys. Each is tied to one environment and is not part of the pulled configuration.                                     | No                       |

Umbraco Cloud returns the values as environment variable names. The CLI writes them to user secrets as configuration keys. For example, `Umbraco__Cloud__Deploy__Settings__ApiKey` becomes `Umbraco:Cloud:Deploy:Settings:ApiKey`.

{% hint style="info" %}
Umbraco Cloud deployments never include `.env` or `.env.*` files. User secrets are stored outside your project folder, so they are never part of an artifact.
{% endhint %}

## Pull the configuration from Umbraco Cloud

### Connect your local project to a Cloud project

Run `umbraco cloud configuration connect` once for each local project. Run the command in the folder of your Umbraco project, or point to the project with `--project`. The command connects the project to Umbraco Cloud, then pulls the configuration of the default environment.

1. Connect the project with your project ID:

```bash
umbraco cloud configuration connect --project-id <project-id>
```

2. Enter the CI/CD API key when prompted. The key is not shown as you type.

When running the command above, the following happens:

* The CLI checks the project ID and key with Umbraco Cloud.
* The CLI sets the `UserSecretsId` in your `.csproj` file to `umbraco-cloud-<project-id>`.
* The CLI saves the API key in its own credentials file in your user profile, outside your repository.
* The CLI pulls the configuration into the user secrets of your project.

The output lists only the names of the values, never the values themselves.

{% hint style="info" %}
Commit the change to your `.csproj` file. The CLI uses the `UserSecretsId` to find the project, and everyone on your team gets the same user secrets ID.
{% endhint %}

Run the command again to enter a regenerated API key, or to switch to another project. When you switch, the CLI copies your own user secrets to the new project. The values pulled for the previous project are not copied.

### Update the configuration

Run `umbraco cloud configuration pull` to get the latest values:

```bash
umbraco cloud configuration pull
```

The command replaces the values from the last pull and removes values that Umbraco Cloud no longer returns. Your own user secrets are kept, unless they use the same key as a pulled value.

To pull the configuration of another environment, add `--environment <environment-alias>`.

### Use the values in your local site

ASP.NET Core loads user secrets by default when the site runs in the Development environment. You do not need extra configuration to use the pulled values.

## Next steps

To run your project locally and deploy your changes to Umbraco Cloud, see the [How to Deploy to Cloud When working locally article](deploy-from-local.md).

## Related articles

* [Artifact Deployment Overview](./)
* [Umbraco CLI](../umbraco-cli/)
* [How to Deploy to Cloud When working locally](deploy-from-local.md)
* [Umbraco CI/CD Flow](../../build-and-customize-your-solution/handle-deployments-and-environments/umbraco-cicd/)
* [Working with a Cloud database locally](../../build-and-customize-your-solution/set-up-your-project/databases/cloud-database/local-database.md)
