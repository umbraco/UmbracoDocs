---
description: >-
  Set up an Azure Pipelines pipeline that builds your Umbraco website and
  deploys it to Umbraco Cloud with Artifact Deployments.
tags:
  - early-access
  - invite-only
---

# How to Deploy Using Azure Pipelines

With Artifact Deployments, your own pipeline builds the website, and Umbraco Cloud deploys the result. In this article, you register a pipeline in Azure DevOps and learn how a deployment pipeline for Umbraco Cloud is structured.

The pipeline uses the [Umbraco CLI](https://github.com/umbraco/Umbraco.Cli) to upload the published website and start the deployment. Complete, ready-to-copy pipelines are available in the [Umbraco Cloud Samples repository](https://github.com/umbraco/Umbraco.Cloud.Samples).

{% hint style="warning" %}
The Umbraco CLI commands in this article are not released yet. Command names, options, and output can change before release.
{% endhint %}

## Prerequisites

* An Umbraco Cloud project that uses Artifact Deployments.
* The **Cloud Project ID** and the **CI/CD API Key**, from **Deployments** > **Pipelines** in the Cloud Portal.
* An Azure DevOps project with permission to create pipelines, variable groups, and environments.
* Your Umbraco website in a Git repository that Azure Pipelines can access, such as Azure Repos or GitHub.

The pipeline installs the Umbraco CLI on the build agent, so you don't need to install anything locally.

## Register the Pipeline in Azure DevOps

Azure Pipelines runs a pipeline from a YAML file in your repository. Before the first run, store the Umbraco Cloud credentials in Azure DevOps so the pipeline can read them.

### Store the Umbraco Cloud credentials

The Umbraco CLI reads the project ID and the API key from the `UMBRACO_CLOUD_PROJECT_ID` and `UMBRACO_CLOUD_API_KEY` environment variables.

1. Go to **Pipelines** > **Library** in your Azure DevOps project.
2. Select **+ Variable group**.
3. Name the group `umbraco-cloud`.
4. Add the `UMBRACO_CLOUD_PROJECT_ID` and `UMBRACO_CLOUD_API_KEY` variables.
5. Select the lock icon next to `UMBRACO_CLOUD_API_KEY` to make it secret.
6. Select **Save**.

The variable group holds these variables:

| Variable                   | Value                | Secret |
| -------------------------- | -------------------- | ------ |
| `UMBRACO_CLOUD_PROJECT_ID` | The Cloud Project ID | No     |
| `UMBRACO_CLOUD_API_KEY`    | The CI/CD API Key    | Yes    |

{% hint style="info" %}
Azure Pipelines does not pass secret variables to scripts automatically. Map the variables in the `env:` block of each step that runs the Umbraco CLI.
{% endhint %}

### Add the pipeline file to your repository

1. Add an `azure-pipelines.yml` file to the root of your repository. Start from the [Azure Pipelines sample](https://github.com/umbraco/Umbraco.Cloud.Samples/tree/main/examples/01-azure-pipelines-simple).
2. Set the `projectPath` variable to the path of your website's `.csproj` file.
3. Set the `environmentAlias` variable to the Umbraco Cloud environment you deploy to, for example `live`.
4. Commit and push the file.

Run `umbraco cloud environments list` to see the aliases of your environments.

### Create the pipeline

1. Go to **Pipelines** and select **New pipeline**.
2. Select where your code is stored, and then select your repository.
3. Select **Existing Azure Pipelines YAML file**.
4. Select the branch and the `/azure-pipelines.yml` path, and then select **Continue**.
5. Review the pipeline, and select **Run**.

The first run asks you to permit access to the `umbraco-cloud` variable group and the deployment environment. Select **View** > **Permit** to continue.

## How a Deployment Pipeline Works

A deployment pipeline for Umbraco Cloud has two stages. The Build stage publishes the website, and the Deploy stage uploads the output to Umbraco Cloud and deploys it.

<figure><img src="../../.gitbook/assets/azure-pipelines-deployment-pipeline.png" alt="Diagram of the Azure Pipelines pipeline: the Build stage publishes the website and stores it as a pipeline artifact, and the Deploy stage installs the Umbraco CLI, uploads the artifact, and starts the deployment."><figcaption></figcaption></figure>

The Deploy stage uploads the build once and deploys it by its ID. Every environment you deploy to gets exactly the same build.

### Trigger and variables

The pipeline runs on every push to `main`. The variables connect the pipeline to your project and your Umbraco Cloud environment.

{% code title="azure-pipelines.yml" %}
```yaml
trigger:
  branches:
    include:
      - main

pr: none

variables:
  - group: umbraco-cloud
  - name: projectPath
    value: src/MySite/MySite.csproj
  - name: environmentAlias
    value: live
```
{% endcode %}

### Build stage

The Build stage installs the .NET SDK and runs `dotnet publish` in the `Release` configuration. The `PublishPipelineArtifact@1` task stores the output as a pipeline artifact named `site`.

Add your own steps here, such as running tests or building front-end assets. Umbraco Cloud deploys the published output as it is, so the artifact must contain everything the website needs to run.

### Deploy stage

The Deploy stage runs as a deployment job. A deployment job targets an Azure DevOps environment, named after the `environmentAlias` variable, for example `umbraco-cloud-live`. The job downloads the `site` artifact automatically. Azure DevOps creates the environment on the first run.

The stage runs these steps:

1. Installs the Umbraco CLI as a .NET tool, and adds the .NET tools folder to the `PATH` for the later steps.
2. Uploads the published website with `umbraco cloud artifacts create`, and reads the `artifactId` from the JSON output.
3. Starts the deployment with `umbraco cloud deployments create`, using the `artifactId` and the environment alias.

{% code title="azure-pipelines.yml (Deploy stage, shortened)" %}
```yaml
- bash: |
    set -euo pipefail

    artifactId="$(umbraco cloud artifacts create \
      --path "$(Pipeline.Workspace)/site" \
      --output json \
      --no-progress | jq -r '.artifactId // empty')"

    umbraco cloud deployments create \
      --artifact-id "$artifactId" \
      --environment "$(environmentAlias)" \
      --output json \
      --no-progress
  displayName: Deploy to Umbraco Cloud
  env:
    UMBRACO_CLOUD_API_KEY: $(UMBRACO_CLOUD_API_KEY)
    UMBRACO_CLOUD_PROJECT_ID: $(UMBRACO_CLOUD_PROJECT_ID)
```
{% endcode %}

The `--output json` and `--no-progress` options make the output machine-readable, so the pipeline can read values with `jq`. The full sample also fails the step when the output has no `artifactId` or `deploymentId`.

The `umbraco cloud deployments create` command waits until the deployment completes or fails. By default, it waits up to 15 minutes. Add `--timeout 30m` to wait longer.

The command exits with code `3` when the deployment fails, and `4` when the wait times out. After a timeout, the deployment continues on Umbraco Cloud. Exit code `5` means Umbraco Cloud rejected the project ID or API key.

### Extend the pipeline

* **Approvals**: Go to **Pipelines** > **Environments**, open the environment, and add an approval check. The Deploy stage then waits for approval before it runs.
* **More environments**: Add a Deploy stage per environment, for example Staging and then Live. Upload the artifact in the first stage, and pass the `artifactId` to the later stages as an output variable.
* **Deployments without downtime**: With Rolling Updates, the pipeline deploys to a deployment slot, checks the slot, and swaps it into Live. If the check fails, the pipeline rejects the deployment and Live keeps running. See the [rolling updates sample](https://github.com/umbraco/Umbraco.Cloud.Samples/tree/main/examples/03-rolling-updates).

## Run and Verify the Deployment

1. Push a change to `main`, or select **Run pipeline** on the pipeline in Azure DevOps.
2. Open the run, and follow the Build and Deploy stages.
3. Open the **Deploy to Umbraco Cloud** step to see the `artifactId`, the `deploymentId`, and the deployment state.
4. Open the environment in the Cloud Portal, and check that the website runs the new version.

The environment restarts while the new version starts. Use Rolling Updates for deployments without downtime.

## Related Resources

* [Umbraco Cloud Samples](https://github.com/umbraco/Umbraco.Cloud.Samples): Complete pipelines for Azure Pipelines and GitHub Actions.
* [Deployment with Azure Pipelines](https://github.com/umbraco/Umbraco.Cloud.Samples/tree/main/examples/01-azure-pipelines-simple)
* [Rolling updates](https://github.com/umbraco/Umbraco.Cloud.Samples/tree/main/examples/03-rolling-updates)
* [Umbraco CLI](https://github.com/umbraco/Umbraco.Cli): Source code, installation, and command reference for the Umbraco CLI.
* [Artifact Deployment Overview](./)
* [How to Deploy using GitHub Actions](deploy-with-github-actions.md)
