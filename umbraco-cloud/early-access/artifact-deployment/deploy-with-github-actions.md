---
description: >-
  Generate a GitHub Actions workflow with the Umbraco CLI that builds your
  website and deploys it to Umbraco Cloud with Artifact Deployments.
tags:
  - early-access
  - invite-only
---

# How to Deploy Using GitHub Actions

With Artifact Deployments, your own workflow builds the website, and Umbraco Cloud deploys the result. In this article, you generate a workflow with the [Umbraco CLI](../umbraco-cli/) and set it up in GitHub. You also learn how the workflow is structured.

The Umbraco CLI fits the workflow to the environments of your Umbraco Cloud project. The generated file is a starting point that you own and can change.

## Prerequisites

* An Umbraco Cloud project that uses Artifact Deployments.
* The **Cloud Project ID** and the **CI/CD API Key**, from **Deployments** > **Pipelines** in the Cloud Portal.
* A GitHub repository with your Umbraco website, cloned to your machine.
* Admin access to the repository, to create secrets and environments.
* The Umbraco CLI version 0.2.1 or later. For more information, see the [Umbraco CLI](../umbraco-cli/) article.

## Generate the Workflow

Run the commands in this section from your local clone of the repository.

1. Connect the repository to your Umbraco Cloud project. Skip this step if the repository is already connected, for example, because you created the project with `umbraco new --project-id`.

```bash
umbraco cloud configuration connect --project-id <project-id>
```

2. Enter the CI/CD API key when prompted.
3. Generate the workflow:

```bash
umbraco cloud pipelines create --provider github
```

The command writes `.github/workflows/umbraco-cloud.yml` at the root of the repository. The output shows the environments the workflow deploys to, and what to set up before the first run:

```
Wrote .github/workflows/umbraco-cloud.yml: deploys to dev → live. Runs on pushes to main.
Before the first run:
  - Add the repository secret UMBRACO_CLOUD_API_KEY: the CI/CD API key from the Cloud Portal.
  - Add required reviewers to the GitHub environment "live" to approve deployments to it.
```

The CLI fills in these values for you:

| Value               | Source                                                                                          |
| ------------------- | ----------------------------------------------------------------------------------------------- |
| Deploy jobs         | The mainline environments of your Cloud project, in promotion order                             |
| Project ID          | The Cloud project your repository is connected to                                               |
| Path to the website | The web project in your repository. Use `--project` to choose another project                   |
| Trigger branch      | The default branch of your repository                                                           |
| .NET SDK version    | The target framework of the web project, and `global.json` if your repository has one            |
| Umbraco CLI version | The version that generated the file                                                             |

Flexible environments are not included in the workflow.

{% hint style="info" %}
Add `--dry-run` to print the workflow instead of writing the file.

The command does not replace an existing file. To generate the workflow again, for example after adding an environment, add `--force`. The `--force` option overwrites your own changes to the file.
{% endhint %}

## Set Up the Workflow in GitHub

Store the API key in GitHub before you push the workflow file. The push to the default branch starts the first run.

### Store the API key

1. Go to **Settings** > **Secrets and variables** > **Actions** in your repository.
2. Select **New repository secret**.
3. Enter `UMBRACO_CLOUD_API_KEY` as the name, and the CI/CD API Key as the value.
4. Select **Add secret**.

{% hint style="warning" %}
The CI/CD API key can deploy to every environment of the project. Never store the key in the workflow file. The project ID is not a secret and is part of the generated file.
{% endhint %}

### Require approval before a deployment

Each deploy job runs in a GitHub environment with the same name as the Umbraco Cloud environment. Add required reviewers to approve a deployment before it starts.

{% hint style="warning" %}
Without required reviewers, a push to the default branch deploys to every environment in the workflow, including Live.
{% endhint %}

1. Go to **Settings** > **Environments** in your repository.
2. Select **New environment**.
3. Enter the alias of the Umbraco Cloud environment as the name, for example `live`, and select **Configure environment**.
4. Select **Required reviewers**, add the reviewers, and save the protection rules.

### Push the workflow

Commit and push the generated file to the default branch:

```bash
git add .github/workflows/umbraco-cloud.yml
git commit -m "Add Umbraco Cloud deployment workflow"
git push
```

GitHub registers the workflow and starts the first run. The workflow appears on the **Actions** tab as **Deploy to Umbraco Cloud**.

## How the Workflow Works

The generated workflow has one `build` job and one deploy job per environment. The `build` job publishes the website and uploads it to Umbraco Cloud as an artifact. The deploy jobs then deploy the artifact to one environment at a time.

<figure><img src="../../.gitbook/assets/github-actions-deployment-workflow.png" alt="Diagram of the generated GitHub Actions workflow: the build job publishes the website and uploads it to Umbraco Cloud, and the deploy-dev and deploy-live jobs deploy the same artifact by its ID, one after the other."><figcaption></figcaption></figure>

The website is built and uploaded once. Every environment gets exactly the same build.

The examples in this section are from a workflow generated for a project with the environments `dev` and `live`.

### Triggers and settings

The workflow runs on every push to the default branch, and on demand from the **Actions** tab. The `concurrency` group makes sure only one deployment runs at a time. A second run waits instead of cancelling the first.

{% code title=".github/workflows/umbraco-cloud.yml (comments removed)" %}
```yaml
name: Deploy to Umbraco Cloud

on:
  push:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: umbraco-cloud
  cancel-in-progress: false

env:
  UMBRACO_CLOUD_PROJECT_ID: "<project-id>"
  UMBRACO_CLI_VERSION: "0.2.1"
```
{% endcode %}

To upgrade the Umbraco CLI in the workflow, change `UMBRACO_CLI_VERSION`.

### build job

The `build` job checks out the code, and installs the .NET SDK and the Umbraco CLI. The `umbraco cloud artifacts create --project` command then runs `dotnet publish` in the `Release` configuration and uploads the output.

{% code title=".github/workflows/umbraco-cloud.yml (build job, shortened)" %}
```yaml
- name: Publish and upload
  id: upload
  env:
    UMBRACO_CLOUD_API_KEY: ${{ secrets.UMBRACO_CLOUD_API_KEY }}
    PROJECT_PATH: "src/MySite/MySite.csproj"
  run: |
    umbraco cloud artifacts create \
      --project "$PROJECT_PATH" \
      --version "${{ github.run_number }}" \
      --output json \
      --no-progress | tee "$RUNNER_TEMP/artifact.json"
    id="$(jq -r '.artifactId // empty' "$RUNNER_TEMP/artifact.json")"
    if [[ -z "$id" ]]; then
      echo "::error::No artifactId in the artifacts create output."
      exit 1
    fi
    echo "artifact_id=$id" >> "$GITHUB_OUTPUT"
```
{% endcode %}

The job reads the `artifactId` from the JSON output and passes it to the deploy jobs as a job output.

Add your own steps before **Publish and upload**, such as running tests or building front-end assets. Umbraco Cloud deploys the published output as it is, so the output must contain everything the website needs to run.

### Deploy jobs

Each deploy job is named after the alias of an environment, for example `deploy-dev` and `deploy-live`. A deploy job only starts when the job before it has succeeded.

{% code title=".github/workflows/umbraco-cloud.yml (deploy-live job, shortened)" %}
```yaml
deploy-live:
  name: "Deploy to live"
  needs: [build, deploy-dev]
  runs-on: ubuntu-latest
  environment: "live"
  steps:
    # Install the .NET SDK and the Umbraco CLI first.

    - name: Deploy
      env:
        UMBRACO_CLOUD_API_KEY: ${{ secrets.UMBRACO_CLOUD_API_KEY }}
        ARTIFACT_ID: ${{ needs.build.outputs.artifact_id }}
        ENVIRONMENT_ALIAS: "live"
        DEPLOYMENT_MESSAGE: "Run ${{ github.run_number }} of ${{ github.workflow }}"
      run: |
        umbraco cloud deployments create \
          --artifact-id "$ARTIFACT_ID" \
          --environment "$ENVIRONMENT_ALIAS" \
          --message "$DEPLOYMENT_MESSAGE" \
          --output json \
          --no-progress
```
{% endcode %}

The `umbraco cloud deployments create` command waits until the deployment completes or fails. By default, it waits up to 15 minutes. Add `--timeout 30m` to wait longer.

The command exits with code `3` when the deployment fails, and `4` when the wait times out. After a timeout, the deployment continues on Umbraco Cloud. Exit code `5` means Umbraco Cloud rejected the project ID or API key.

### Deployments without downtime

When an environment has Rolling Updates enabled, the CLI generates a rolling update job for that environment instead. The job deploys to the deployment slot, runs your checks, and swaps the new version live. For more information, see the [How to Deploy Using Rolling Updates with Pipelines](rolling-updates/rolling-updates-with-pipelines.md) article.

## Run and Verify the Deployment

1. Push a change to the default branch. You can also go to the **Actions** tab, select **Deploy to Umbraco Cloud**, and select **Run workflow**.
2. Open the run, and follow the `build` job and the deploy jobs.
3. Open the **Deploy** step of a deploy job to see the deployment ID and the deployment state.
4. Open the environment in the Cloud Portal, and check that the website runs the new version.

With a standard deployment, the environment restarts while the new version starts. Use Rolling Updates for deployments without downtime.

## Related Resources

* [Umbraco CLI](../umbraco-cli/)
* [Umbraco CLI on GitHub](https://github.com/umbraco/Umbraco.Cli): Source code and command reference for the Umbraco CLI.
* [Artifact Deployment Overview](./)
* [How to Deploy Using Azure Pipelines](deploy-with-azure-pipelines.md)
* [How to Deploy Using Rolling Updates with Pipelines](rolling-updates/rolling-updates-with-pipelines.md)
