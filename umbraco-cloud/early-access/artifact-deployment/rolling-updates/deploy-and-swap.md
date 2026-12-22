---
description: >-
  Deploy an artifact to a deployment slot with the Umbraco CLI, preview the new
  version, and swap it live or reject it.
tags:
  - early-access
  - invite-only
---

# Deploy and Swap

You deploy to the deployment slot with the Umbraco CLI. The CLI uses the Umbraco Cloud CI/CD API.

## Before you begin

This article assumes that the .NET SDK and the Umbraco CLI are installed. For more information, see the [Umbraco CLI article](../../umbraco-cli/).

* Get the project ID and the CI/CD API key from the Cloud Portal under **Deployments** > **Pipelines**.
* Connect your local repository to the Umbraco Cloud project. The command asks for the project ID and the CI/CD API key.

```bash
umbraco cloud configuration connect
```

* In a pipeline, set the `UMBRACO_CLOUD_PROJECT_ID` and `UMBRACO_CLOUD_API_KEY` environment variables instead. Store the API key in the pipeline's secret store.

## Deploy an artifact to the deployment slot

1. Publish your website:

```bash
dotnet publish <path-to-project-file> --configuration Release --output publish
```

2. Upload the published output to Umbraco Cloud as an artifact:

```bash
umbraco cloud artifacts create --path publish
```

The output shows the artifact ID. To deploy an earlier artifact instead, find its ID with `umbraco cloud artifacts list`.

3. Deploy the artifact to the deployment slot of the environment with the `--slot` option:

```bash
umbraco cloud deployments create --artifact-id <artifact-id> --environment <environment-alias> --slot
```

The command waits until the deployment is ready on the slot. The output shows the following:

* The deployment ID
* The deployment state `AwaitingSwap`
* The slot URL
* When the deployment expires

By default, the command waits up to 15 minutes. Use `--timeout` to wait longer.

By default, a deployment waits two hours for a swap. Use `--max-swap-wait` to set a duration in whole minutes, between `1m` and `24h`. Umbraco Cloud rejects an expired deployment, and the Live environment keeps running the current version.

To check the deployment later, run `umbraco cloud deployments list`. To show one deployment, run `umbraco cloud deployments status --deployment-id <deployment-id>`.

## Preview the new version

Open the slot URL from the command output and check the website. You can also find the slot URL in the Cloud Portal under **Deployments** > **Rolling Updates**.

The deployment slot uses the same basic authentication and IP allow-list as the Live environment. In a pipeline, the agent that checks the slot needs the same credentials or an allow-listed IP address.

{% hint style="warning" %}
The deployment slot connects to the Live database. Changes you make on the slot, such as content edits, affect the Live website.
{% endhint %}

## Swap the deployment slot with the environment

Swap the deployment slot into the Live environment. Pass the deployment ID from the output of `umbraco cloud deployments create`:

```bash
umbraco cloud deployments swap --environment <environment-alias> --deployment-id <deployment-id>
```

Before the swap, Umbraco Cloud runs the health check against the deployment slot. Traffic moves to the new version only when the health check passes. For more information, see [Configure the health check](./#configure-the-health-check).

If the new version is not ready to go live, reject the deployment instead. The Live environment keeps running the current version.

```bash
umbraco cloud deployments reject --environment live --deployment-id <deployment-id>
```

### Automate the swap in a pipeline

The Umbraco CLI can generate a pipeline that deploys to the slot, runs your checks, and swaps or rejects the deployment. For more information, see the [How to Deploy Using Rolling Updates with Pipelines](rolling-updates-with-pipelines.md) article.

To write the steps yourself, read the deployment ID and slot URL from the JSON output. Pass the deployment ID to swap or reject, so only the deployment you checked goes live. The `--output` (`-o`) option accepts `text` or `json`.

{% code title="deploy.sh" %}
```bash
# Example: check the deployment slot, then swap or reject the deployment.

artifactId=$(umbraco cloud artifacts create --path publish -o json | jq -r .artifactId)
result=$(umbraco cloud deployments create --artifact-id "$artifactId" --environment live --slot -o json)
deploymentId=$(echo "$result" | jq -r .deploymentId)
slotUrl=$(echo "$result" | jq -r .slotUrl)

if ./check-site.sh "$slotUrl"; then
  umbraco cloud deployments swap --environment live --deployment-id "$deploymentId"
else
  umbraco cloud deployments reject --environment live --deployment-id "$deploymentId"
fi
```
{% endcode %}

`check-site.sh` is a placeholder for your own checks against the slot URL.

The swap command exits with code `0` when the new version is live. Exit code `3` means the deployment was not swapped, and Live still runs the previous version. Exit code `1` means the swap failed, and the new version can already be live.

### Roll forward instead of swapping back

The recommended approach is to roll forward. If a deployment has a problem, fix the issue and deploy a new version. Swapping back restores the previous code, but the database keeps any migrations the new version ran. The previous code then runs against a database it was not built for.
