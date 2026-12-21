---
description: >-
  Set up a GitHub Actions workflow that deploys to a deployment slot, checks the
  slot, and swaps it live with Rolling Updates.
tags:
  - early-access
  - invite-only
---

# How to Deploy Using Rolling Updates with Pipelines

With Rolling Updates, your pipeline deploys the new version to a deployment slot while Live keeps serving visitors. In this article, you set up a GitHub Actions workflow that checks the slot and swaps it live. If the check fails, the workflow rejects the deployment, and Live keeps running the current version.

The article builds on the [rolling updates sample](https://github.com/umbraco/Umbraco.Cloud.Samples/tree/main/examples/03-rolling-updates) in the [Umbraco Cloud Samples repository](https://github.com/umbraco/Umbraco.Cloud.Samples). The same sample also has an Azure Pipelines version of the workflow. The Azure Pipelines version keeps the script in `scripts/`. The Azure Pipelines version reads the Live URL and basic authentication credentials from the `umbraco-cloud` variable group. The workflow uses the [Umbraco CLI](https://github.com/umbraco/Umbraco.Cli) for every call to Umbraco Cloud.

For how Rolling Updates work and how to enable them, see the [Rolling Updates article](./). For the CLI commands on their own, see the [Deploy and Swap article](deploy-and-swap.md).

{% hint style="warning" %}
The Umbraco CLI commands in this article are not released yet. Command names, options, and output can change before release.
{% endhint %}

## Prerequisites

* An Umbraco Cloud project that uses Artifact Deployments.
* The Live environment on a Dedicated plan, with Rolling Updates enabled.
* A health check path configured in the Cloud Portal, if you don't want to use the default (`/umbraco/api/health/ready`). Umbraco Cloud runs the health check against the slot before it moves traffic.
* The **Cloud Project ID** and the **CI/CD API Key**, from **Deployments** > **Pipelines** in the Cloud Portal.
* A GitHub repository with your Umbraco website, and admin access to create environments, secrets, and variables.

If you have not deployed with GitHub Actions before, start with the [How to Deploy using GitHub Actions article](../deploy-with-github-actions.md). This article uses the same setup and adds the slot, the check, and the swap.

## How a Rolling Update Pipeline Works

The pipeline deploys the new version to the deployment slot, checks it, and swaps it live only when the check passes. Every other outcome rejects the deployment.

<figure><img src="../../../.gitbook/assets/rolling-updates-pipeline-flow.png" alt="Flowchart of the rolling update pipeline: build and upload, deploy to the slot, then swap into Live if the slot check passes, or reject the deployment if it fails."><figcaption></figcaption></figure>

The pipeline passes the deployment ID to `swap` and `reject`. Only the deployment that the pipeline checked can go live.

## Set Up the Workflow in GitHub

The workflow needs a GitHub environment with the Umbraco Cloud credentials, the workflow file, and a smoke check script.

### Create the GitHub environment

1. Go to **Settings** > **Environments** in your repository.
2. Select **New environment**, and name it `umbraco-cloud-live`.
3. Add the secrets and variables from the table below to the environment.

The environment holds these secrets and variables:

| Name                       | Type     | Value                                                         |
| -------------------------- | -------- | ------------------------------------------------------------- |
| `UMBRACO_CLOUD_API_KEY`    | Secret   | The CI/CD API Key                                             |
| `UMBRACO_CLOUD_PROJECT_ID` | Variable | The Cloud Project ID                                          |
| `UMBRACO_CLOUD_LIVE_URL`   | Variable | The Live URL, for example `https://www.example.com`           |
| `UMBRACO_CLOUD_BASIC_AUTH` | Secret   | Optional. `user:password` when Live uses basic authentication |

The deployment slot uses the same basic authentication and IP allow-list as Live. The runner that checks the slot needs the credentials or an allow-listed IP address.

### Add the workflow and the smoke check script

1. Copy [deploy-rolling.yml](https://github.com/umbraco/Umbraco.Cloud.Samples/blob/main/examples/03-rolling-updates/github-actions/deploy-rolling.yml) to `.github/workflows/deploy-rolling.yml` in your repository.
2. Copy [smoke-check.sh](https://github.com/umbraco/Umbraco.Cloud.Samples/blob/main/examples/03-rolling-updates/scripts/smoke-check.sh) to `.github/scripts/smoke-check.sh`.
3. Make the script executable:

```bash
git update-index --chmod=+x .github/scripts/smoke-check.sh
```

4. Set `PROJECT_PATH` in the workflow to the path of your website's `.csproj` file.
5. Commit and push the files to `main`.

The push starts the first rolling update.

## Walk Through the Workflow

The workflow has a `build` job and a `deploy-live` job. The `concurrency` group allows one rolling update at a time, so two runs never compete for the slot.

### Build and mark the build

The `build` job publishes the website and writes the commit SHA to `wwwroot/build-info.txt`. The smoke check reads this build marker to prove that a URL runs this exact build.

{% code title=".github/workflows/deploy-rolling.yml" %}
```yaml
- name: Write build marker
  run: |
    mkdir -p publish/wwwroot
    echo "${{ github.sha }}" > publish/wwwroot/build-info.txt
```
{% endcode %}

`build-info.txt` is public and shows the commit SHA. Use another value, such as the run number, if you don't want to expose the SHA.

### Upload and deploy to the slot

The `deploy-live` job runs in the `umbraco-cloud-live` environment. The job uploads the artifact with `umbraco cloud artifacts create`. The job then starts the deployment to the slot with the `--slot` and `--no-wait` options, and waits for the slot with `umbraco cloud deployments status`.

{% code title=".github/workflows/deploy-rolling.yml (shortened)" %}
```yaml
- name: Deploy to the deployment slot
  id: slot
  env:
    ARTIFACT_ID: ${{ steps.artifact.outputs.artifact_id }}
  run: |
    umbraco cloud deployments create \
      --artifact-id "$ARTIFACT_ID" \
      --environment live \
      --slot \
      --max-swap-wait 30m \
      --no-wait \
      --output json \
      --no-progress | tee started.json
    id="$(jq -r '.deploymentId // empty' started.json)"
    if [[ -z "$id" ]]; then exit 1; fi
    echo "deployment_id=$id" >> "$GITHUB_OUTPUT"

    umbraco cloud deployments status \
      --deployment-id "$id" \
      --wait \
      --output json \
      --no-progress | tee slot.json
    state="$(jq -r '.deploymentState // empty' slot.json)"
    slot_url="$(jq -r '.slotUrl // empty' slot.json)"
    if [[ "$state" != "AwaitingSwap" || -z "$slot_url" ]]; then exit 1; fi
    echo "slot_url=$slot_url" >> "$GITHUB_OUTPUT"
```
{% endcode %}

The step starts the deployment with `--no-wait` and records the deployment ID before it waits. If the wait fails or times out, the reject step still has the right deployment to reject. The step fails unless the deployment awaits a swap and has a slot URL.

`--max-swap-wait 30m` makes Umbraco Cloud reject the deployment if nothing swaps it within 30 minutes. The default is two hours.

### Check the slot

`smoke-check.sh` retries until the slot returns `200` and serves the expected build marker. Replace or extend the script with your own checks, such as end-to-end tests.

{% code title=".github/workflows/deploy-rolling.yml" %}
```yaml
- name: Smoke check the deployment slot
  run: .github/scripts/smoke-check.sh "${{ steps.slot.outputs.slot_url }}" "${{ github.sha }}"
```
{% endcode %}

The script keeps trying for 300 seconds by default. Set `SMOKE_TIMEOUT` and `SMOKE_INTERVAL` to change the timing. Set `SMOKE_MARKER_PATH` to read the build marker from another path than `/build-info.txt`.

### Swap or reject

When the slot check passes, `umbraco cloud deployments swap` moves traffic to the new version. Umbraco Cloud runs its own health check against the slot before it swaps. The workflow then checks Live.

{% code title=".github/workflows/deploy-rolling.yml (shortened)" %}
```yaml
- name: Swap the deployment slot into Live
  id: swap
  run: |
    umbraco cloud deployments swap \
      --environment live \
      --deployment-id "${{ steps.slot.outputs.deployment_id }}" \
      --no-progress

- name: Smoke check Live
  run: .github/scripts/smoke-check.sh "$LIVE_URL" "${{ github.sha }}"

- name: Reject the deployment (Live unchanged)
  if: (failure() || cancelled()) && steps.swap.outcome != 'success' && steps.slot.outputs.deployment_id != ''
  env:
    DEPLOYMENT_ID: ${{ steps.slot.outputs.deployment_id }}
  run: umbraco cloud deployments reject --environment live --deployment-id "$DEPLOYMENT_ID" --no-progress
```
{% endcode %}

The reject step runs when any step before the swap fails, or when someone cancels the run. The reject step never runs after a successful swap.

After the swap, the workflow runs the smoke check against Live. The job reads the Live URL from the `UMBRACO_CLOUD_LIVE_URL` variable. If the Live check fails, roll forward with a fix.

### Add an approval before the swap

To approve each rolling update by hand, split `deploy-live` into two jobs. The first job deploys to the slot and checks it. The second job swaps, and runs in an environment with required reviewers. Keep `--max-swap-wait` long enough to cover the approval.

## Things to Know

* **The slot uses the Live database.** Database and content migrations run against the Live database as soon as the new version starts on the slot. Content edits made on the slot also affect Live.
* **Make database changes backward compatible.** Split breaking schema changes into two deployments: first add the new structure, then remove the old one. See the [Managing Database Migrations](database-migrations.md) article.
* **Use a standard deployment for major upgrades.** For major upgrades of Umbraco CMS, Forms, Deploy, or Commerce, disable Rolling Updates. Then deploy with the workflow from the [How to Deploy using GitHub Actions article](../deploy-with-github-actions.md).
* **Roll forward.** If Live has a problem after the swap, fix the issue and deploy a new version. Swapping back restores the old code, but not the database.

## Related Resources

* [Rolling updates sample](https://github.com/umbraco/Umbraco.Cloud.Samples/tree/main/examples/03-rolling-updates): The GitHub Actions workflow, the Azure Pipelines version, and the smoke check script.
* [Umbraco Cloud Samples](https://github.com/umbraco/Umbraco.Cloud.Samples): All deployment samples for Umbraco Cloud.
* [Umbraco CLI](https://github.com/umbraco/Umbraco.Cli): Source code, installation, and command reference for the Umbraco CLI.
* [Rolling Updates](./)
* [Deploy and Swap](deploy-and-swap.md)
* [Managing Database Migrations](database-migrations.md)
