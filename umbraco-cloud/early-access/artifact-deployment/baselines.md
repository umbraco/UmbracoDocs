---
description: >-
  Build and manage your own Baseline setup for Umbraco Cloud projects that use
  Artifact Deployments.
tags:
  - early-access
  - invite-only
---

# Managing Baselines Projects Using Artifact Deployments

On Git Deployments, a Baseline is a managed parent and child setup. Umbraco Cloud links a Baseline project to its Child projects and pushes changes from the Baseline to the children. For more information, see the [Baselines](../../begin-your-cloud-journey/creating-a-cloud-project/baselines.md) article.

Artifact Deployments projects do not have a Git deployment repository on the environment. The built-in Baseline feature is therefore not available for Artifact Deployments projects.

You can build a similar setup yourself. You manage the code, the branching strategy, and the pipelines outside of Umbraco Cloud. The setup takes more administrative work on your side. In return, you get more freedom to build and release the baseline and each child project independently.

In this article, you learn how the setup differs from Baselines on Git Deployments and what you need to manage.

The [Baseline projects sample](https://github.com/umbraco/Umbraco.Cloud.Samples/tree/main/examples/04-baselines) in the [Umbraco Cloud Samples repository](https://github.com/umbraco/Umbraco.Cloud.Samples) has ready-to-copy pipelines for this setup. The sample covers both GitHub Actions and Azure Pipelines.

## Baselines on Git Deployments and Artifact Deployments

The table compares the managed Baseline feature with a Baseline setup that you manage yourself.

|                                 | Git Deployments                                            | Artifact Deployments                               |
| ------------------------------- | ---------------------------------------------------------- | -------------------------------------------------- |
| Create a child project          | Select a Baseline project in the **Create Project** wizard | Create a normal Artifact Deployments project       |
| Link between baseline and child | Managed by Umbraco Cloud                                   | Managed in your own repository as branches         |
| Overview of child projects      | **Manage child projects** page in the Cloud Portal         | Not shown in the Cloud Portal                      |
| Push changes to children        | **Update selected** in the Cloud Portal                    | Merge the baseline branch and run your pipeline    |
| Resolve merge conflicts         | In the Git repository of the child environment             | In your own repository, per child branch           |
| Schema changes                  | Pushed from the Baseline to the children                   | Part of the code, merged through branches          |
| Upgrades                        | Pushed from the Baseline to the children                   | Package versions updated on the baseline branch    |
| Starter content                 | **Restore from Baseline** in the backoffice                | Startup code you write, deployed with the artifact |
| Disconnect a child              | Disconnect from the Cloud Portal                           | An administrative task in your own setup           |

## What you need to manage

To run a Baseline setup with Artifact Deployments, you manage the following:

* Projects on Umbraco Cloud
* A branching strategy for your codebase
* User permissions and branch policies
* Merging the baseline branch into child branches
* Pipelines for rolling out changes to the child projects

## Projects on Umbraco Cloud

The baseline and every child are standalone Artifact Deployments projects. You create each project through the normal **Create Project** wizard and choose Artifact Deployment as the deployment type.

Umbraco Cloud does not know about the relationship between the projects. The Cloud Portal does not show which projects are children of a baseline. The **Manage child projects** page is not available.

Each project has its own project ID and API key under **Deployments** > **Pipelines**. Your pipeline uses these values to deploy to the right project.

### Seeding content in child projects

**Restore from Baseline** is not available for Artifact Deployments projects. Each child project starts without content.

To give child projects starter content, you can write code on the baseline branch that creates the content when the website starts. The code ships to every child as part of the artifact. You build and maintain this custom approach yourself.

The code runs every time the website starts. Make sure the code:

* Checks whether the content exists before it creates anything.
* Does not overwrite content that editors have changed.

### Disconnecting a child project

There is no disconnect action in the Cloud Portal. Disconnecting a child project is an administrative task in your own setup. For example, you can:

* Stop merging the baseline branch into the child branch.
* Archive the child branch.
* Move the child branch to its own repository.

## Branching strategy

Keep the baseline and all child projects in a single repository. Each child project is represented as a branch in that repository.

* The baseline lives on a development branch, for example `baseline`.
* Each child project has its own long-lived branch, for example `child/customer-a`.

Make shared changes on the baseline branch first. Then merge them into the child branches. Keep child-specific code and configuration on the child branch only.

With Artifact Deployments, schema such as Document Types, Data Types, and templates is read-only in the backoffice. Schema changes are part of your code. Schema changes from the baseline reach the children through the same merges as any other code change.

## User permissions and branch policies

Set up permissions and branch policies to control who can change what.

* Restrict who can push to the baseline branch. A change to the baseline affects every child project.
* Require pull requests and reviews before changes are merged into the baseline branch or a child branch.
* Limit push rights on each child branch to the people responsible for that child project.
* Store each child's API key in your pipeline's secret store. Never commit API keys to the repository.

{% hint style="warning" %}
Branch policies control who can change a branch, not who can read it. Everyone with read access to the repository can see the code of every child project. If child projects belong to different customers and their code must stay separate, consider a repository per child project instead.
{% endhint %}

## Merging the baseline branch into child branches

Changes reach the child projects when you merge the baseline branch into each child branch. The flow looks like this:

1. Merge the change into the baseline branch.
2. Open a pull request from the baseline branch into each child branch.
3. Resolve merge conflicts for each child.
4. Merge the pull request. The child's pipeline deploys the change.

Schema changes made on a child branch can conflict with schema changes from the baseline. For example, a child adds a property to a Document Type that the baseline also changes. Keep shared schema on the baseline branch. Limit schema on child branches to changes that only that child needs.

Upgrades follow the same flow. Umbraco Cloud does not upgrade Artifact Deployments projects automatically. Update the package versions on the baseline branch, then merge the upgrade into each child branch.

Merge the baseline branch into the child branches regularly. Child branches that fall behind collect more conflicts and are harder to update.

## Pipelines for rolling out changes

Every deployment to a child project follows the same steps. The pipeline builds the child branch and publishes the application with `dotnet publish`. The pipeline then deploys the artifact to the child's project with the Umbraco CLI. The pipeline uses the child's own `UMBRACO_CLOUD_PROJECT_ID` and `UMBRACO_CLOUD_API_KEY`.

Each child project has its own environments, such as Development, Staging, and Live. Decide how your pipeline moves a change through them. For example, deploy to Development on every merge, then deploy the same artifact to Live after an approval.

There are two approaches to structuring your pipelines.

The [Baseline projects sample](https://github.com/umbraco/Umbraco.Cloud.Samples/tree/main/examples/04-baselines) has both approaches for GitHub Actions and Azure Pipelines. In both approaches, a shared template builds and deploys one child. Every child is then deployed the same way.

### One pipeline that deploys all children

A single pipeline goes through each child branch and its project, then builds and deploys each one.

In the sample, the pipeline deploys a pilot child first and then the other children in parallel. For the pipeline files, see [rollout-all-children.yml for GitHub Actions](https://github.com/umbraco/Umbraco.Cloud.Samples/blob/main/examples/04-baselines/github-actions/rollout-all-children.yml) and [rollout-all-children.yml for Azure Pipelines](https://github.com/umbraco/Umbraco.Cloud.Samples/blob/main/examples/04-baselines/azure-pipelines/rollout-all-children.yml).

This approach is a good fit when one team owns every child project. You maintain one pipeline and control the rollout from one place.

Consider the following:

* A failure for one child can block or complicate the rollout for the rest.
* The pipeline needs access to the API keys of every child project.
* The run time grows as you add more child projects.

### A pipeline per child

Each child branch has its own pipeline. A merge into the child branch triggers the pipeline for that child only.

For the pipeline files, see [deploy-child.yml for GitHub Actions](https://github.com/umbraco/Umbraco.Cloud.Samples/blob/main/examples/04-baselines/github-actions/deploy-child.yml) and [deploy-customer-a.yml for Azure Pipelines](https://github.com/umbraco/Umbraco.Cloud.Samples/blob/main/examples/04-baselines/azure-pipelines/deploy-customer-a.yml). In Azure Pipelines, you make a copy of the file for each child.

This approach is a good fit when child projects have different owners or release schedules. Each child deploys independently, and each pipeline only has access to its own API key.

Consider the following:

* You have more pipelines to maintain.
* A change to the pipeline must be applied to every child.

To reduce maintenance, keep a shared pipeline template on the baseline branch. The template then reaches every child through the normal merges.

{% hint style="info" %}
Roll out changes to a pilot child project first, then to the rest. For Live deployments without downtime, see the [Rolling Updates article](rolling-updates/).
{% endhint %}

## Moving an existing Baseline setup to Artifact Deployments

You can move an existing Baseline setup from Git Deployments to Artifact Deployments. The move is technically possible, but it is complex both technically and administratively.

The move involves the following steps:

1. Gather the owners of all child projects and agree to move to a single repository.
2. Clone each child project and add it to the single repository as its own branch. The child projects do not share Git history, so each branch needs a common starting point with the baseline branch.
3. Move each project to Artifact Deployments.
4. Establish processes for the Artifact Deployments flow, such as branch policies, reviews, and rollouts.

The complexity grows with the number of child projects and stakeholders.

## Related articles

* [Artifact Deployment Overview](./)
* [Baselines](../../begin-your-cloud-journey/creating-a-cloud-project/baselines.md)
* [Manage Baseline Children](../../build-and-customize-your-solution/handle-deployments-and-environments/manage-baseline-children.md)
* [How to Deploy using GitHub Actions](deploy-with-github-actions.md)
* [How to Deploy using Azure Pipelines](deploy-with-azure-pipelines.md)
* [Umbraco CLI](../umbraco-cli/)
* [Rolling Updates](rolling-updates/)
* [Baseline projects sample](https://github.com/umbraco/Umbraco.Cloud.Samples/tree/main/examples/04-baselines): Workflows and pipelines for a Baseline setup with GitHub Actions and Azure Pipelines.
* [Umbraco Cloud Samples](https://github.com/umbraco/Umbraco.Cloud.Samples): All deployment samples for Umbraco Cloud.
