---
description: >-
  Set up a GitHub Actions workflow that builds your Umbraco website and deploys
  it to Umbraco Cloud with Artifact Deployments.
tags:
  - early-access
  - invite-only
---

# How to Deploy Using GitHub Actions

With Artifact Deployments, your own workflow builds the website, and Umbraco Cloud deploys the result. In this article, you register a workflow in GitHub and learn how a deployment workflow for Umbraco Cloud is structured.

The workflow uses the [Umbraco CLI](https://github.com/umbraco/Umbraco.Cli) to upload the published website and start the deployment. Complete, ready-to-copy workflows are available in the [Umbraco Cloud Samples repository](https://github.com/umbraco/Umbraco.Cloud.Samples).

{% hint style="warning" %}
The Umbraco CLI commands in this article are not released yet. Command names, options, and output can change before release.
{% endhint %}

## Prerequisites

* An Umbraco Cloud project that uses Artifact Deployments.
* The **Cloud Project ID** and the **CI/CD API Key**, from **Deployments** > **Pipelines** in the Cloud Portal.
* A GitHub repository with your Umbraco website.
* Admin access to the repository, to create environments, secrets, and variables.

The workflow installs the Umbraco CLI on the runner, so you don't need to install anything locally.

## Register the Workflow in GitHub

GitHub Actions runs every workflow file in the `.github/workflows/` folder of your repository. Before the first run, create a GitHub environment and store the Umbraco Cloud credentials in it.

### Create a GitHub environment

A GitHub environment groups the credentials for one Umbraco Cloud environment. You can also add protection rules, such as required reviewers.

1. Go to **Settings** > **Environments** in your repository.
2. Select **New environment**.
3. Name the environment `umbraco-cloud-live`, and select **Configure environment**.

### Store the Umbraco Cloud credentials

The Umbraco CLI reads the project ID and the API key from the `UMBRACO_CLOUD_PROJECT_ID` and `UMBRACO_CLOUD_API_KEY` environment variables.

1. On the `umbraco-cloud-live` environment page, select **Add environment secret**.
2. Add `UMBRACO_CLOUD_API_KEY` with the CI/CD API Key as the value.
3. Select **Add environment variable**.
4. Add `UMBRACO_CLOUD_PROJECT_ID` with the Cloud Project ID as the value.

The environment now holds these values:

| Name                       | Type     | Value                |
| -------------------------- | -------- | -------------------- |
| `UMBRACO_CLOUD_API_KEY`    | Secret   | The CI/CD API Key    |
| `UMBRACO_CLOUD_PROJECT_ID` | Variable | The Cloud Project ID |

{% hint style="info" %}
You can also add the secret and the variable at repository level under **Settings** > **Secrets and variables** > **Actions**. Environment-level values only reach jobs that run in that environment.
{% endhint %}

### Add the workflow file

1. Create the file `.github/workflows/deploy.yml` in your repository. Start from the [GitHub Actions sample](https://github.com/umbraco/Umbraco.Cloud.Samples/tree/main/examples/02-github-actions-simple).
2. Set `PROJECT_PATH` to the path of your website's `.csproj` file.
3. Set `ENVIRONMENT_ALIAS` to the Umbraco Cloud environment you deploy to, for example `live`.
4. Commit and push the file to `main`.

Run `umbraco cloud environments list` to see the aliases of your environments.

GitHub registers the workflow when the file reaches the default branch. The workflow then appears on the **Actions** tab, and the push starts the first run.

## How a Deployment Workflow Works

A deployment workflow for Umbraco Cloud has two jobs. The `build` job publishes the website, and the `deploy` job uploads the output to Umbraco Cloud and deploys it.

<figure><img src="../../.gitbook/assets/github-actions-deployment-workflow.png" alt="Diagram of the GitHub Actions workflow: the build job publishes the website and stores it as an artifact, and the deploy job installs the Umbraco CLI, uploads the artifact, and starts the deployment."><figcaption></figcaption></figure>

The `deploy` job uploads the build once and deploys it by its ID. Every environment you deploy to gets exactly the same build.

### Triggers and settings

The workflow runs on every push to `main`, and on demand from the **Actions** tab. The `concurrency` group makes sure only one deployment runs at a time. A second run waits instead of cancelling the first.

{% code title=".github/workflows/deploy.yml" %}
```yaml
name: Deploy to Umbraco Cloud

on:
  push:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: deploy-umbraco-cloud
  cancel-in-progress: false

permissions:
  contents: read

env:
  PROJECT_PATH: src/MySite/MySite.csproj
  ENVIRONMENT_ALIAS: live
```
{% endcode %}

### build job

The `build` job checks out the code, installs the .NET SDK, and runs `dotnet publish` in the `Release` configuration. The `actions/upload-artifact` action stores the output as a workflow artifact named `site`.

Set `include-hidden-files: true` on the upload. Without the setting, folders such as `.well-known/` are left out of the artifact.

Add your own steps here, such as running tests or building front-end assets. Umbraco Cloud deploys the published output as it is, so the artifact must contain everything the website needs to run.

### deploy job

The `deploy` job runs in the `umbraco-cloud-live` GitHub environment, so it can read the secret and the variable you stored there. The job maps them to the environment variables that the Umbraco CLI reads.

The job runs these steps:

1. Downloads the `site` artifact from the `build` job.
2. Installs the Umbraco CLI as a .NET tool. Add `--version <x.y.z>` to the install command to pin a version.
3. Uploads the published website with `umbraco cloud artifacts create`, and reads the `artifactId` from the JSON output.
4. Starts the deployment with `umbraco cloud deployments create`, using the `artifactId` and the environment alias.

{% code title=".github/workflows/deploy.yml (deploy job, shortened)" %}
```yaml
deploy:
  needs: build
  runs-on: ubuntu-latest
  environment: umbraco-cloud-live
  env:
    UMBRACO_CLOUD_API_KEY: ${{ secrets.UMBRACO_CLOUD_API_KEY }}
    UMBRACO_CLOUD_PROJECT_ID: ${{ vars.UMBRACO_CLOUD_PROJECT_ID }}
  steps:
    # Download the artifact, set up .NET, and install the Umbraco CLI first.

    - name: Upload artifact to Umbraco Cloud
      id: artifact
      run: |
        umbraco cloud artifacts create \
          --path publish \
          --output json \
          --no-progress | tee artifact.json
        echo "artifact_id=$(jq -r '.artifactId' artifact.json)" >> "$GITHUB_OUTPUT"

    - name: Deploy to ${{ env.ENVIRONMENT_ALIAS }}
      env:
        ARTIFACT_ID: ${{ steps.artifact.outputs.artifact_id }}
      run: |
        umbraco cloud deployments create \
          --artifact-id "$ARTIFACT_ID" \
          --environment "$ENVIRONMENT_ALIAS" \
          --output json \
          --no-progress
```
{% endcode %}

The `--output json` and `--no-progress` options make the output machine-readable, so the workflow can read values with `jq`. The full sample also fails the step when the output has no `artifactId` or `deploymentId`, and writes the result to the job summary.

The `umbraco cloud deployments create` command waits until the deployment completes or fails. By default, it waits up to 15 minutes. Add `--timeout 30m` to wait longer.

The command exits with code `3` when the deployment fails, and `4` when the wait times out. After a timeout, the deployment continues on Umbraco Cloud. Exit code `5` means Umbraco Cloud rejected the project ID or API key.

### Extend the workflow

* **Approvals**: Add required reviewers to the `umbraco-cloud-live` environment. The `deploy` job then waits for approval before it runs.
* **More environments**: Add a job per environment, for example `deploy-stage` and then `deploy-live` with `needs: deploy-stage`. Upload the artifact in the first job, expose the `artifactId` as a job output, and deploy the same artifact in the later jobs.
* **Deployments without downtime**: With Rolling Updates, the workflow deploys to a deployment slot, checks the slot, and swaps it into Live. If the check fails, the workflow rejects the deployment and Live keeps running. See the [rolling updates sample](https://github.com/umbraco/Umbraco.Cloud.Samples/tree/main/examples/03-rolling-updates).

## Run and Verify the Deployment

1. Push a change to `main`, or go to the **Actions** tab, select **Deploy to Umbraco Cloud**, and select **Run workflow**.
2. Open the run, and follow the `build` and `deploy` jobs.
3. Check the job summary for the `deploymentId` and the deployment state.
4. Open the environment in the Cloud Portal, and check that the website runs the new version.

The environment restarts while the new version starts. Use Rolling Updates for deployments without downtime.

## Related Resources

* [Umbraco Cloud Samples](https://github.com/umbraco/Umbraco.Cloud.Samples): Complete workflows for GitHub Actions and Azure Pipelines.
* [Deployment with GitHub Actions](https://github.com/umbraco/Umbraco.Cloud.Samples/tree/main/examples/02-github-actions-simple)
* [Rolling updates](https://github.com/umbraco/Umbraco.Cloud.Samples/tree/main/examples/03-rolling-updates)
* [Umbraco CLI](https://github.com/umbraco/Umbraco.Cli): Source code, installation, and command reference for the Umbraco CLI.
* [Artifact Deployment Overview](./)
* [How to Deploy using Azure Pipelines](deploy-with-azure-pipelines.md)
