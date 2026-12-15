# Artifact Deployments Quick Start

In this article, you go from an empty folder to a running Umbraco site on the live environment of your Umbraco Cloud project. You create the project with the Umbraco CLI and run it locally. Then you publish it, upload it as an artifact, and deploy the artifact.
The article covers five steps:

1. Create a new Umbraco Cloud project locally.
2. Run Umbraco locally.
3. Build and publish the project.
4. Create the artifact.
5. Deploy the artifact to the live environment.

## Prerequisites

* An Umbraco Cloud project that uses Artifact Deployments. For more information, see the Managing a new Artifact Deployment Project article (#REF).
* An environment with the alias live in the project.
* The .NET SDK 10 or later.
* The Umbraco CLI, installed. For more information, see the Umbraco CLI article (#REF).
* The project ID and CI/CD API key of your project. Find both in the Cloud Portal under Deployments > Pipelines.

Warning: The CI/CD API key can deploy to every environment of the project. Treat the key as a secret and never store it in your source code.
