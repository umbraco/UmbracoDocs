---
description: >-
  Generate a pipeline with the Umbraco CLI that deploys to a deployment slot,
  checks the slot, and swaps it live with Rolling Updates.
tags:
  - early-access
  - invite-only
---

# How to Deploy Using Rolling Updates with Pipelines

With Rolling Updates, your pipeline deploys the new version to a deployment slot while Live keeps serving visitors. In this article, you generate a pipeline with the [Umbraco CLI](../../umbraco-cli/) and add your own check of the slot. If the check fails, the pipeline rejects the deployment, and Live keeps running the current version.

The Umbraco CLI generates pipelines for GitHub Actions and Azure Pipelines. The examples in this article use GitHub Actions. The Azure Pipelines version has the same steps.

For how Rolling Updates work and how to enable them, see the [Rolling Updates](./) article. For the CLI commands on their own, see the [Deploy and Swap](deploy-and-swap.md) article.

## Prerequisites

* An Umbraco Cloud project that uses Artifact Deployments.
* The Live environment on a Dedicated plan, with Rolling Updates enabled.
* A health check path configured in the Cloud Portal, if you don't want to use the default (`/umbraco/api/health/ready`). Umbraco Cloud runs the health check against the slot before it moves traffic.
* A local clone of your repository, connected to the Umbraco Cloud project with `umbraco cloud configuration connect`.
* The Umbraco CLI version 0.2.1 or later. For more information, see the [Umbraco CLI](../../umbraco-cli/) article.

## How a Rolling Update Pipeline Works

The pipeline deploys the new version to the deployment slot, checks it, and swaps it live only when the check passes. If a step before the swap fails, or someone cancels the run, the pipeline rejects the deployment.

<figure><img src="../../../.gitbook/assets/rolling-updates-pipeline-flow.png" alt="Flowchart of the rolling update pipeline: build and upload, deploy to the slot, then swap into Live if the slot check passes, or reject the deployment if it fails."><figcaption></figcaption></figure>

The pipeline passes the deployment ID to `swap` and `reject`. Only the deployment that the pipeline checked can go live.

## Generate the Pipeline

Enable Rolling Updates on the environment before you generate the pipeline. The Umbraco CLI looks up your environments and writes a rolling update for each one that has a deployment slot. The other environments get a standard deployment.

1. Run the command for your CI system from your local clone of the repository.

{% tabs %}
{% tab title="GitHub Actions" %}
```bash
umbraco cloud pipelines create --provider github
```
{% endtab %}

{% tab title="Azure Pipelines" %}
```bash
umbraco cloud pipelines create --provider azure-devops
```
{% endtab %}
{% endtabs %}

2. Check that the output lists a rolling update for the environment:

```
Wrote .github/workflows/umbraco-cloud.yml: deploys to dev → live (rolling update on live). Runs on pushes to main.
```

3. Add your own check of the slot. See [Check the slot](#check-the-slot).
4. Set up the API key and approvals, and push the file. Follow the article for your CI system:
   * [How to Deploy Using GitHub Actions](../deploy-with-github-actions.md#set-up-the-workflow-in-github)
   * [How to Deploy Using Azure Pipelines](../deploy-with-azure-pipelines.md)

{% hint style="info" %}
Did you generate the pipeline before you enabled Rolling Updates? Run the command again with `--force` to replace the file. The `--force` option overwrites your own changes. To copy only the rolling update into your existing file, use `--dry-run` to print the pipeline instead.
{% endhint %}

## Walk Through the Rolling Update

The `build` job publishes the website and uploads the artifact, as in a standard deployment. The `deploy-live` job then runs the rolling update. In Azure Pipelines, the same steps are in the `Deploy_live` stage.

### Deploy to the slot

The job starts the deployment to the slot with the `--slot` and `--no-wait` options. The job then waits for the slot with `umbraco cloud deployments status`.

{% code title=".github/workflows/umbraco-cloud.yml (shortened)" %}
```yaml
- name: Deploy to the deployment slot
  id: slot
  env:
    UMBRACO_CLOUD_API_KEY: ${{ secrets.UMBRACO_CLOUD_API_KEY }}
    ARTIFACT_ID: ${{ needs.build.outputs.artifact_id }}
    DEPLOYMENT_MESSAGE: "Run ${{ github.run_number }} of ${{ github.workflow }}"
  run: |
    umbraco cloud deployments create \
      --artifact-id "$ARTIFACT_ID" \
      --environment "$ENVIRONMENT_ALIAS" \
      --message "$DEPLOYMENT_MESSAGE" \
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
    if [[ "$state" != "AwaitingSwap" ]]; then exit 1; fi
    echo "slot_url=$(jq -r '.slotUrl // empty' slot.json)" >> "$GITHUB_OUTPUT"
```
{% endcode %}

The step records the deployment ID before it waits. If the wait fails or times out, the reject step still has the right deployment to reject. The step fails unless the deployment awaits a swap.

`--max-swap-wait 30m` makes Umbraco Cloud reject the deployment if nothing swaps it within 30 minutes. Increase the value if your checks take longer. Without the option, the limit is two hours.

### Check the slot

The generated **Verify the deployment slot** step is a placeholder that only prints the slot URL. Until you replace the placeholder, the pipeline swaps the new version live without running a check of your own.

{% code title=".github/workflows/umbraco-cloud.yml (generated)" %}
```yaml
- name: Verify the deployment slot
  env:
    SLOT_URL: ${{ steps.slot.outputs.slot_url }}
  run: echo "Add your checks of $SLOT_URL here."
```
{% endcode %}

Replace the `run` command with your own checks, such as a smoke test or end-to-end tests. The following example requests the slot URL, and retries up to 10 times. The step fails if the website keeps returning an error.

{% code title=".github/workflows/umbraco-cloud.yml (example check)" %}
```yaml
- name: Verify the deployment slot
  env:
    SLOT_URL: ${{ steps.slot.outputs.slot_url }}
  run: |
    curl --fail --silent --show-error --location \
      --retry 10 --retry-delay 15 --retry-all-errors \
      --output /dev/null "$SLOT_URL"
```
{% endcode %}

The deployment slot uses the same basic authentication and IP allow-list as Live. The runner that checks the slot needs the credentials or an allow-listed IP address. Store the credentials as secrets in your CI system.

### Swap or reject

When the check passes, `umbraco cloud deployments swap` moves traffic to the new version. Umbraco Cloud runs its own health check against the slot before it swaps.

{% code title=".github/workflows/umbraco-cloud.yml (shortened)" %}
```yaml
- name: Swap the deployment slot
  id: swap
  env:
    UMBRACO_CLOUD_API_KEY: ${{ secrets.UMBRACO_CLOUD_API_KEY }}
    DEPLOYMENT_ID: ${{ steps.slot.outputs.deployment_id }}
  run: umbraco cloud deployments swap --environment "$ENVIRONMENT_ALIAS" --deployment-id "$DEPLOYMENT_ID" --no-progress

- name: Reject the deployment
  if: (failure() || cancelled()) && steps.swap.outcome != 'success' && steps.slot.outputs.deployment_id != ''
  env:
    UMBRACO_CLOUD_API_KEY: ${{ secrets.UMBRACO_CLOUD_API_KEY }}
    DEPLOYMENT_ID: ${{ steps.slot.outputs.deployment_id }}
  run: umbraco cloud deployments reject --environment "$ENVIRONMENT_ALIAS" --deployment-id "$DEPLOYMENT_ID" --no-progress
```
{% endcode %}

The reject step runs when the swap or any step before it fails, or when someone cancels the run. The reject step never runs after a successful swap.

To check Live after the swap, add a step after **Swap the deployment slot**. If the Live check fails, roll forward with a fix.

### Add an approval before the swap

Required reviewers on the GitHub environment, or an approval on the Azure DevOps environment, apply before the deployment to the slot starts.

To approve the swap itself, split the rolling update into two jobs or stages. The first one deploys to the slot and checks it. The second one swaps, and runs in an environment that requires approval. Increase `--max-swap-wait` to cover the time the approval takes.

## Things to Know

* **The slot uses the Live database.** Database and content migrations run against the Live database as soon as the new version starts on the slot. Content edits made on the slot also affect Live.
* **Make database changes backward compatible.** Split breaking schema changes into two deployments: first add the new structure, then remove the old one. See the [Managing Database Migrations](database-migrations.md) article.
* **Use a standard deployment for major upgrades.** For major upgrades of Umbraco CMS, Forms, Deploy, or Commerce, disable Rolling Updates. Then deploy without the `--slot` option. See the [How to Deploy to Cloud When Working Locally](../deploy-from-local.md) article.
* **Roll forward.** If Live has a problem after the swap, fix the issue and deploy a new version. Swapping back restores the old code, but not the database.

## Related Resources

* [Umbraco CLI](../../umbraco-cli/)
* [Umbraco CLI on GitHub](https://github.com/umbraco/Umbraco.Cli): Source code and command reference for the Umbraco CLI.
* [Rolling Updates](./)
* [Deploy and Swap](deploy-and-swap.md)
* [Managing Database Migrations](database-migrations.md)
