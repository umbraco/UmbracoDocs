---
description: >-
  Create an Umbraco project with the Umbraco CLI, run it locally, and deploy it
  to the live environment of an Artifact Deployment project.
tags:
  - early-access
  - invite-only
---

# Artifact Deployments Quick Start

In this article, you go from an empty folder to a running Umbraco site on the live environment of your Umbraco Cloud project. You create the project with the Umbraco CLI and run it locally. Then you publish it, upload it as an artifact, and deploy the artifact.

The article covers five steps:

1. Create a new Umbraco Cloud project locally.
2. Run Umbraco locally.
3. Build and publish the project.
4. Create the artifact.
5. Deploy the artifact to the live environment.

## Prerequisites

* An Umbraco Cloud project that uses Artifact Deployments. For more information, see the [Managing a new Artifact Deployment Project article](create-an-artifact-deployment-project.md).
* An environment with the alias live in the project.
* The .NET SDK 10 or later.
* The Umbraco CLI, installed. For more information, see the [Umbraco CLI article](../umbraco-cli/).
* The project ID and CI/CD API key of your project. Find both in the Cloud Portal under Deployments > Pipelines.

{% hint style="warning" %}
The CI/CD API key can deploy to every environment of the project. Treat the key as a secret and never store it in your source code.
{% endhint %}

## Step 1: Create a new Umbraco Cloud project locally

The `umbraco new` command creates the project and connects it to your Umbraco Cloud project in one step.

1. Create an empty folder for the project and navigate to it:

```bash
mkdir MySite
cd MySite
```

2. Create the project with your project ID:

```bash
umbraco new --name MySite --project-id <project-id>
```

3. Enter the CI/CD API key when prompted. The key is not shown as you type.

The `--project-id` option marks the project for Umbraco Cloud. The deployment type defaults to Artifact Deployments.

When running the command above, the following happens:

* A project is created in `src/MySite`, with a solution file and `.gitignore` files.
* The required Umbraco Cloud packages, including Umbraco Deploy and Umbraco Forms, are added.
* The `UserSecretsId` in the project file is set to `umbraco-cloud-<project-id>`.
* The API key is saved in the credentials file of the CLI, outside your project folder.
* The configuration of your Cloud project is pulled into the user secrets of the project.
* The project is restored and built.

{% hint style="info" %}
Commit the change to the project file. The CLI uses the UserSecretsId to find your Cloud project, so later commands need no project ID.
{% endhint %}

## Step 2: Run Umbraco locally

You need to run the project once before you publish it. On the first run, Umbraco installs unattended and Umbraco Deploy generates the schema files in `umbraco/Deploy/Revision`, along with other files the site needs.

1. Run the project from the folder you created in Step 1:

```bash
dotnet run --project src/MySite
```

2. Open the URL shown in the terminal output.
3. Log in to the backoffice.
4. Stop the site with `Ctrl+C` when you are done.

The site runs in the Development environment and loads the pulled configuration from user secrets. The configuration includes the Umbraco ID values that the backoffice login needs.

{% hint style="info" %}
With Artifact Deployments, the backoffice on Umbraco Cloud is read-only for schema.

Make schema changes, such as Document Types and Data Types, in your local site. Commit the files in `umbraco/Deploy/Revision` to your source code.
{% endhint %}

## Step 3: Build and publish the project

Publish the project in the `Release` configuration to a `publish` folder:

```bash
dotnet publish src/MySite --configuration Release --output publish
```

The `publish` folder holds the complete, ready-to-run output of your site, with `Umbraco.Core.dll` at its root. Umbraco Cloud runs the output as it is and builds no code.

## Step 4: Create the artifact

1. Upload the `publish` folder to Umbraco Cloud as an artifact:

```bash
umbraco cloud artifacts create --path publish
```

2. Copy the artifact ID from the terminal output. You need the ID in the next step.

When running the command above, the following happens:

* The CLI zips the `publish` folder and uploads it.
* Umbraco Cloud checks the uploaded artifact.
* The CLI prints the artifact ID and the command to deploy the artifact.

The CLI finds your Cloud project from the `UserSecretsId` and the saved API key. You do not need to pass the project ID.

{% hint style="info" %}
Add `--version` or `--description` to label the artifact, for example with a build number. To find the ID of an uploaded artifact later, run `umbraco cloud artifacts list`.

To publish and upload in one command, run `umbraco cloud artifacts create --project src/MySite`. The CLI publishes the project to a temporary folder, uploads it, and removes the folder.
{% endhint %}

## Step 5: Deploy the artifact to the live environment

1. Deploy the artifact to the environment with the alias `live`:

```bash
umbraco cloud deployments create --artifact-id <artifact-id> --environment live
```

2. Wait for the deployment to finish.

The command shows the progress of the deployment and waits until the deployment completes or fails.

A completed deployment ends with a line like the following:

```
Deployment <deployment-id> of artifact <artifact-id> to live: Completed in 3m 7s.
```

3. Open the `live` environment from the Cloud Portal to check the result.

To see earlier deployments, run `umbraco cloud deployments list`.

You can deploy the same artifact to other environments. Run `umbraco cloud deployments create` again with the alias of the other environment. To list the aliases of your environments, run `umbraco cloud environments list`.

## Next steps

To deploy automatically on every change, generate a CI/CD pipeline with the Umbraco CLI. The `umbraco cloud pipelines create` command writes a pipeline that builds your website and deploys it to your Cloud environments.

The project must be in a Git repository. Set the `--provider` option to `github` or `azure-devops`:

```bash
umbraco cloud pipelines create --provider github
```

To set up the generated pipeline, see the article for your CI system:

* [How to Deploy Using GitHub Actions](deploy-with-github-actions.md)
* [How to Deploy Using Azure Pipelines](deploy-with-azure-pipelines.md)

## Related articles

* [Artifact Deployment Overview](./)
* [Managing Project Configuration and Local Development](local-development.md)
* [How to Deploy to Cloud When working locally](deploy-from-local.md)
* [Umbraco CLI](../umbraco-cli/)
