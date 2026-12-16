---
description: >-
  Run your Umbraco project locally and deploy your changes to an Umbraco Cloud
  environment with the Umbraco CLI.
tags:
  - early-access
  - invite-only
---

# How to Deploy to Cloud When Working Locally

With Artifact Deployments, you can run your Umbraco project on your machine and deploy it to Umbraco Cloud with the Umbraco CLI. In this article, you learn how to run your project locally and deploy your changes to an environment.

Before you start, connect your local project to your Cloud project and pull the configuration. For more information, see the [Managing Project Configuration and Local Development article](local-development.md).

## Prerequisites

* A local Umbraco project connected to an Umbraco Cloud project that uses Artifact Deployments. The configuration must be pulled using `umbraco cloud configuration connect`.
* The [.NET SDK 10](https://dotnet.microsoft.com/download) or later.
* The Umbraco CLI, installed. For more information, see the [Umbraco CLI article](../umbraco-cli/).

## Umbraco Deploy settings

The configuration you pull with the Umbraco CLI includes the Umbraco Deploy settings and secrets. You do not configure Umbraco Deploy locally.

## Run the project locally

Run the project on your machine in the Development environment. The site loads the pulled configuration from user secrets.

```bash
dotnet run --project src/MySite
```

## Deploy your changes

With Artifact Deployments, the backoffice on Umbraco Cloud is read-only for schema. Make schema changes locally and include the files in `umbraco/Deploy/Revision` in your source code. Then deploy through your pipeline.

To deploy from your machine, publish the project, create an artifact on Umbraco Cloud, and deploy the artifact to an environment:

```bash
dotnet publish src/MySite --configuration Release --output publish
umbraco cloud artifacts create --path publish
umbraco cloud deployments create --artifact-id <artifact-id> --environment <environment-alias>
```

The CLI reads the project ID from the `UserSecretsId` of your project, and the API key from its credentials file. To find the ID of an existing artifact, run `umbraco cloud artifacts list`. To follow your deployments, run `umbraco cloud deployments list`.

### Deploy to a slot first

To deploy to a slot first, add the `--slot` option to `umbraco cloud deployments create`. Then make the deployment live with the following command:

```bash
umbraco cloud deployments swap --environment <environment-alias> --deployment-id <deployment-id>
```

To discard the deployment, run the following command:

```bash
umbraco cloud deployments reject --environment <environment-alias> --deployment-id <deployment-id>
```

## Related articles

* [Managing Project Configuration and Local Development](local-development.md)
* [Umbraco CLI](../umbraco-cli/)
* [Artifact Deployment Overview](./)
* [Umbraco CI/CD Flow](../../build-and-customize-your-solution/handle-deployments-and-environments/umbraco-cicd/)
