---
description: >-
  Create a new Umbraco Cloud project that uses Artifact Deployments and deploy
  an existing artifact to a new environment.
tags:
  - early-access
  - invite-only
---

# Managing a New Artifact Deployment Project

## Create a new Artifact Deployment project

Creating a new Artifact Deployment project is part of the normal project creation process.

1. Select **Create Project** in the top-right corner.
2. Select **Umbraco Cloud**.
3. Follow the wizard until you can select the deployment type.
4. Choose **Artifact Deployment**.

<figure><img src="../../.gitbook/assets/create-project-deployment-type.png" alt="The Choose your deployment type step in the Create Project wizard, with Artifact Deployment selected."><figcaption></figcaption></figure>

## New empty environments

When you create a new environment, the environment is empty and shows an empty screen.

To deploy to your new environment, you have the following options:

* [GitHub Actions](deploy-with-github-actions.md)
* [Azure Pipelines](deploy-with-azure-pipelines.md)
* Locally, using the [Umbraco CLI](../umbraco-cli/)

### Upload an existing artifact using the Umbraco CLI

1. Prepare the API keys of your project. Go to **Deployments** > **Pipelines** on the project and copy the project ID and API key.
2. List the artifacts already uploaded to your project:

```bash
umbraco cloud artifacts list
```

The output looks like the following:

```
ID                                    Created (UTC)     Size      Type      Version  Description
c43f6488-df98-4771-88b3-7e3afa8eb54b  04-12-2026 12:09  161.6 MB  artifact
41f03df9-2e0a-41d8-b7d8-981300a849c8  03-12-2026 11:08  89.9 MB   artifact
2 artifacts.
```

3. Deploy the artifact to the new environment:

```bash
umbraco cloud deployments create --artifact-id 41f03df9-2e0a-41d8-b7d8-981300a849c8 --environment live
```

The output looks like the following:

```
Finding the files to deploy in '**/publish'.
Zipping '**/publish' for an Artifact deployment (published output): 3520 files, 278.2 MB.
Zipping ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 278.2 MiB  00:00:00
Zipped to 89.9 MB.
Uploading artifact (awaiting response) ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 100% 89.9 MiB  00:00:00
Umbraco Cloud is checking the uploaded artifact.
Artifact 41f03df9-2e0a-41d8-b7d8-981300a849c8 uploaded.
Deployment 13f3b793-1c94-4d84-a6fe-efe8300cc009 to live started.
12:08:14 DownloadUri set
12:08:14 Deployment pending
12:08:14 Project information set
12:08:14 Deployment pending
12:08:14 Deployment queued
12:08:15 Project information set
12:08:16 Deployment triggered
12:08:18 Deployment started
12:09:27 Check blocking markers
12:09:30 Create updating marker
12:09:30 Download update
12:09:32 Validate deployment artifact
12:09:32 Zip Deploy
12:09:37 Verify Deployment
12:10:59 KUDU deployment log id: 86ab678c997f412ca152b32696843054
12:10:59 Delete updating marker
12:11:21 Deployment completed
Deployment 13f3b793-1c94-4d84-a6fe-efe8300cc009 of artifact 41f03df9-2e0a-41d8-b7d8-981300a849c8 to live: Completed in 3m 7s. It changed the environment.
```
