---
description: >-
  Information about the early access Artifact Deployment feature on Umbraco
  Cloud.
tags:
  - early-access
  - invite-only
---

# Artifact Deployment Overview

Artifact Deployments let you deploy your Umbraco application to Umbraco Cloud the same way you deploy any other .NET application. You build and publish the application in your own CI/CD pipeline. Umbraco Cloud then deploys the ready-to-run artifact to your environment.

Learn what Artifact Deployments are and how the deployment flow works.

<figure><img src="../../.gitbook/assets/artifact-deployment-overview.gif" alt="Animation of the Artifact Deployment flow: code and schema in your repository, built and published in your CI/CD pipeline, received by Umbraco Cloud, and run on your environment."><figcaption></figcaption></figure>

## What an Artifact Deployment is

An artifact is the complete output of building and publishing your Umbraco application, for example, with `dotnet publish`. The artifact contains everything your website needs to run.

With Artifact Deployments, your pipeline produces the artifact and uploads it to Umbraco Cloud. Umbraco Cloud deploys the artifact to the environment as it is. No code is built on Umbraco Cloud, and the artifact is not committed to a Git repository on the environment.

The deployment flow looks like this:

1. Commit your code and schema changes to your own source code repository.
2. Build, test, and publish your application in your CI/CD pipeline.
3. Upload the artifact to Umbraco Cloud from your pipeline.
4. Umbraco Cloud deploys the artifact to the target environment.

Because the artifact does not change after your pipeline produces it, you know exactly what runs on your environment.
