---
description: >-
  Generate an Azure Pipelines pipeline with the Umbraco CLI that builds your
  website and deploys it to Umbraco Cloud with Artifact Deployments.
tags:
  - early-access
  - invite-only
---

# How to Deploy Using Azure Pipelines

With Artifact Deployments, your own pipeline builds the website, and Umbraco Cloud deploys the result. In this article, you generate a pipeline with the [Umbraco CLI](../umbraco-cli/) and set it up in Azure DevOps. You also learn how the pipeline is structured.

The Umbraco CLI fits the pipeline to the environments of your Umbraco Cloud project. The generated file is a starting point that you own and can change.

## Prerequisites

* An Umbraco Cloud project that uses Artifact Deployments.
* The **Cloud Project ID** and the **CI/CD API Key**, from **Deployments** > **Pipelines** in the Cloud Portal.
* An Azure DevOps project with permission to create pipelines and environments.
* Your Umbraco website in a Git repository that Azure Pipelines can access, such as Azure Repos or GitHub. The repository must be cloned to your machine.
* The Umbraco CLI version 0.2.1 or later. For more information, see the [Umbraco CLI](../umbraco-cli/) article.

## Generate the Pipeline

Run the commands in this section from your local clone of the repository.

1. Connect the repository to your Umbraco Cloud project. Skip this step if the repository is already connected, for example, because you created the project with `umbraco new --project-id`.

```bash
umbraco cloud configuration connect --project-id <project-id>
```

2. Enter the CI/CD API key when prompted.
3. Generate the pipeline:

```bash
umbraco cloud pipelines create --provider azure-devops
```

The command writes `azure-pipelines.yml` at the root of the repository. The output shows the environments the pipeline deploys to, and what to set up before the first run:

```
Wrote azure-pipelines.yml: deploys to dev → live. Runs on pushes to main.
Before the first run:
  - Create a pipeline in Azure DevOps from azure-pipelines.yml.
  - Add the secret variable UMBRACO_CLOUD_API_KEY to the pipeline: the CI/CD API key from the Cloud Portal.
  - Add an approval to the Azure DevOps environment "live" to approve deployments to it.
```

The CLI fills in these values for you:

| Value               | Source                                                                                          |
| ------------------- | ----------------------------------------------------------------------------------------------- |
| Deploy stages       | The mainline environments of your Cloud project, in promotion order                             |
| Project ID          | The Cloud project your repository is connected to                                               |
| Path to the website | The web project in your repository. Use `--project` to choose another project                   |
| Trigger branch      | The default branch of your repository                                                           |
| .NET SDK version    | The target framework of the web project, and `global.json` if your repository has one            |
| Umbraco CLI version | The version that generated the file                                                             |

Flexible environments are not included in the pipeline.

{% hint style="info" %}
Add `--dry-run` to print the pipeline instead of writing the file.

The command does not replace an existing file. To generate the pipeline again, for example after adding an environment, add `--force`. The `--force` option overwrites your own changes to the file.
{% endhint %}

4. Commit and push the generated file to the default branch:

```bash
git add azure-pipelines.yml
git commit -m "Add Umbraco Cloud deployment pipeline"
git push
```

## Set Up the Pipeline in Azure DevOps

Add an approval first if you need one. Then create the pipeline and store the API key in it.

### Require approval before a deployment

Each deploy stage runs in an Azure DevOps environment with the same name as the Umbraco Cloud environment. Add an approval to approve a deployment before it starts.

{% hint style="warning" %}
Without an approval, a push to the default branch deploys to every environment in the pipeline, including Live.
{% endhint %}

1. Go to **Pipelines** > **Environments** in your Azure DevOps project, and create an environment.
2. Enter the alias of the Umbraco Cloud environment as the name, for example `live`.
3. Open the environment, go to **Approvals and checks**, and add an approval.

Azure DevOps creates the environments you don't create yourself on the first run.

### Create the pipeline

1. Go to **Pipelines** and select **New pipeline**.
2. Select where your code is stored, and then select your repository.
3. Select **Existing Azure Pipelines YAML file**.
4. Select the branch and the `/azure-pipelines.yml` path, and then select **Continue**.
5. Select **Variables** > **New variable**.
6. Enter `UMBRACO_CLOUD_API_KEY` as the name, and the CI/CD API Key as the value.
7. Select **Keep this value secret**, and save the variable.
8. Select **Run**.

The first run can ask you to permit access to the deployment environments. Select **View** > **Permit** to continue.

{% hint style="warning" %}
The CI/CD API key can deploy to every environment of the project. Never store the key in the pipeline file. The project ID is not a secret and is part of the generated file.
{% endhint %}

## How the Pipeline Works

The generated pipeline has one Build stage and one deploy stage per environment. The Build stage publishes the website and uploads it to Umbraco Cloud as an artifact. The deploy stages then deploy the artifact to one environment at a time.

<figure><img src="../../.gitbook/assets/azure-pipelines-deployment-pipeline.png" alt="Diagram of the generated Azure Pipelines pipeline: the Build stage publishes the website and uploads it to Umbraco Cloud, and the Deploy_dev and Deploy_live stages deploy the same artifact by its ID, one after the other."><figcaption></figcaption></figure>

The website is built and uploaded once. Every environment gets exactly the same build.

The examples in this section are from a pipeline generated for a project with the environments `dev` and `live`.

### Trigger and variables

The pipeline runs on every push to the default branch. With `batch: true`, pushes made during a run wait and then run together.

{% code title="azure-pipelines.yml (comments removed)" %}
```yaml
trigger:
  batch: true
  branches:
    include:
      - "main"

pr: none

variables:
  - name: UMBRACO_CLOUD_PROJECT_ID
    value: "<project-id>"
  - name: UMBRACO_CLI_VERSION
    value: "0.2.1"
```
{% endcode %}

To upgrade the Umbraco CLI in the pipeline, change `UMBRACO_CLI_VERSION`.

### Build stage

The Build stage installs the .NET SDK and the Umbraco CLI. The `umbraco cloud artifacts create --project` command then runs `dotnet publish` in the `Release` configuration and uploads the output.

{% code title="azure-pipelines.yml (Build stage, shortened)" %}
```yaml
- bash: |
    set -euo pipefail
    umbraco cloud artifacts create \
      --project "$PROJECT_PATH" \
      --version "$(Build.BuildId)" \
      --output json \
      --no-progress | tee "$AGENT_TEMPDIRECTORY/artifact.json"
    artifactId="$(jq -r '.artifactId // empty' "$AGENT_TEMPDIRECTORY/artifact.json")"
    if [[ -z "$artifactId" ]]; then
      echo "##vso[task.logissue type=error]No artifactId in the artifacts create output."
      exit 1
    fi
    echo "##vso[task.setvariable variable=artifactId;isOutput=true]$artifactId"
  name: upload
  displayName: Publish and upload
  env:
    UMBRACO_CLOUD_API_KEY: $(UMBRACO_CLOUD_API_KEY)
    PROJECT_PATH: "src/MySite/MySite.csproj"
```
{% endcode %}

The stage reads the `artifactId` from the JSON output and passes it to the deploy stages as an output variable.

Add your own steps before **Publish and upload**, such as running tests or building front-end assets. Umbraco Cloud deploys the published output as it is, so the output must contain everything the website needs to run.

{% hint style="info" %}
Azure Pipelines does not pass secret variables to scripts automatically. If you add a step that runs the Umbraco CLI, map `UMBRACO_CLOUD_API_KEY` in the `env:` block of the step.
{% endhint %}

### Deploy stages

Each deploy stage is named after the alias of an environment, for example `Deploy_dev` and `Deploy_live`. A deploy stage only starts when the stage before it has succeeded.

{% code title="azure-pipelines.yml (Deploy_live stage, shortened)" %}
```yaml
- stage: Deploy_live
  displayName: "Deploy to live"
  dependsOn: [Build, Deploy_dev]
  variables:
    artifactId: $[ stageDependencies.Build.Build.outputs['upload.artifactId'] ]
  jobs:
    - deployment: Deploy
      environment: "live"
      strategy:
        runOnce:
          deploy:
            steps:
              # Install the .NET SDK and the Umbraco CLI first.

              - bash: |
                  set -euo pipefail
                  umbraco cloud deployments create \
                    --artifact-id "$ARTIFACT_ID" \
                    --environment "$ENVIRONMENT_ALIAS" \
                    --message "$DEPLOYMENT_MESSAGE" \
                    --output json \
                    --no-progress
                displayName: Deploy
                env:
                  UMBRACO_CLOUD_API_KEY: $(UMBRACO_CLOUD_API_KEY)
                  ARTIFACT_ID: $(artifactId)
                  ENVIRONMENT_ALIAS: "live"
                  DEPLOYMENT_MESSAGE: "Run $(Build.BuildNumber) of $(Build.DefinitionName)"
```
{% endcode %}

The `umbraco cloud deployments create` command waits until the deployment completes or fails. By default, it waits up to 15 minutes. Add `--timeout 30m` to wait longer.

The command exits with code `3` when the deployment fails, and `4` when the wait times out. After a timeout, the deployment continues on Umbraco Cloud. Exit code `5` means Umbraco Cloud rejected the project ID or API key.

### Deployments without downtime

When an environment has Rolling Updates enabled, the CLI generates a rolling update stage for that environment instead. The stage deploys to the deployment slot, runs your checks, and swaps the new version live. For more information, see the [How to Deploy Using Rolling Updates with Pipelines](rolling-updates/rolling-updates-with-pipelines.md) article.

## Run and Verify the Deployment

1. Push a change to the default branch, or select **Run pipeline** on the pipeline in Azure DevOps.
2. Open the run, and follow the Build stage and the deploy stages.
3. Open the **Deploy** step of a deploy stage to see the deployment ID and the deployment state.
4. Open the environment in the Cloud Portal, and check that the website runs the new version.

With a standard deployment, the environment restarts while the new version starts. Use Rolling Updates for deployments without downtime.

## Related Resources

* [Umbraco CLI](../umbraco-cli/)
* [Umbraco CLI on GitHub](https://github.com/umbraco/Umbraco.Cli): Source code and command reference for the Umbraco CLI.
* [Artifact Deployment Overview](./)
* [How to Deploy Using GitHub Actions](deploy-with-github-actions.md)
* [How to Deploy Using Rolling Updates with Pipelines](rolling-updates/rolling-updates-with-pipelines.md)
