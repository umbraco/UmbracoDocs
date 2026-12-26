---
description: >-
  Set up a scheduled pipeline that keeps Umbraco minor and patch versions up to
  date on projects that use Artifact Deployments.
tags:
  - early-access
  - invite-only
---

# How to Manage Auto-Upgrades with Artifact Deployments

On projects that deploy with Git, Umbraco Cloud upgrades minor and patch versions for you. Umbraco Cloud can do so because it holds the Git repository and builds the website itself.

With Artifact Deployments, you own the repository and the build pipeline. Umbraco Cloud receives a finished artifact, so Umbraco Cloud cannot change your code or rebuild your website. To keep your project up to date, you add automatic upgrades to your own pipeline instead.

This article describes two ways to add automatic upgrades. Both are available for GitHub Actions and Azure Pipelines as sample [05: Scheduled Umbraco upgrades with Dependabot](https://github.com/umbraco/Umbraco.Cloud.Samples/tree/main/examples/05-auto-upgrade) in the `Umbraco.Cloud.Samples` repository:

* **Pull request**: A scheduled pipeline opens a pull request with the updates. Your team reviews and merges it.
* **Upgrade and deploy**: A scheduled pipeline upgrades, deploys to Live, and commits the updates to your default branch. Nobody reviews the change.

Neither scenario is the right choice for every project. Your development team and your governance requirements decide which one fits.

{% hint style="info" %}
Sample 05 is a reference implementation to take inspiration from. Adapt it to your own pipelines and governance, and maintain it as part of your codebase.
{% endhint %}

## Prerequisites

* An Umbraco Cloud project that uses Artifact Deployments.
* A pipeline in GitHub Actions or Azure Pipelines that builds and deploys your website.
* Your website's package references in a `.csproj` file or in `Directory.Packages.props`.
* Docker on the build agent. The Dependabot CLI runs in a container. The hosted `ubuntu-latest` agents on both CI systems include Docker.
* For the upgrade and deploy scenario: the project ID and the CI/CD API key from the Cloud Portal.

{% hint style="warning" %}
The job file format of the Dependabot CLI is not formally documented and can change. Pin the Dependabot CLI version you have tested.
{% endhint %}

## What Gets Upgraded

The recommended approach is to upgrade minor and patch versions only. Umbraco follows semantic versioning, so minor and patch releases contain no breaking changes to the public API.

Both scenarios run the same Dependabot job, defined in `umbraco-updates.yml`. The job is limited to:

* **Umbraco packages only.** `allowed-updates` lists the package prefixes published by Umbraco HQ, such as `Umbraco.Cms*`, `Umbraco.Forms*`, and `Umbraco.Deploy*`. Community packages such as `Umbraco.Community.*` are left alone.
* **Minor and patch versions only.** An `ignore-conditions` rule skips every `semver-major` update. A site on Umbraco 17 stays on 17.x.
* **One change for all packages.** A dependency group puts every Umbraco update in one pull request or commit. Products released together, such as Umbraco CMS and Umbraco Forms, move together.

{% hint style="info" %}
Major upgrades still require a manual upgrade. Major versions can contain breaking changes that need code changes and testing. For more information, see the [Major Upgrades](../../optimize-and-maintain-your-site/manage-product-upgrades/product-upgrades/major-upgrades.md) article.
{% endhint %}

To upgrade patch versions only, add `version-update:semver-minor` to `update-types` in `ignore-conditions`.

## Scenario 1: Scheduled Pull Request

A scheduled pipeline finds the updates, checks that the website builds, and opens a pull request. Your team reviews and merges the pull request. Your regular deploy pipeline then deploys the change.

The pipeline runs these steps:

* Runs Dependabot read-only and lists the available minor and patch updates.
* Applies the updates to the working tree. When nothing changed, the pipeline stops.
* Runs `dotnet build` to check that the website builds with the updates.
* Pushes the changes to a fresh `auto-upgrade/umbraco` branch and opens a pull request. When a pull request is already open, the pipeline updates it instead.

Each run rebuilds the branch, so the pull request always proposes the latest versions.

### What Your Pipeline Needs

* An update job, such as Dependabot, scoped to Umbraco packages and to minor and patch versions.
* A build step that checks the website builds with the updates before the pull request opens.
* Permission for the pipeline to create a branch and open or update a pull request.

For one way to put these together, see `auto-upgrade-pr.yml` in sample 05.

{% hint style="info" %}
On GitHub, pull requests created with `GITHUB_TOKEN` do not start other workflows. Your regular pull request checks do not run on the upgrade pull request. To run them, create the pull request with a GitHub App token.
{% endhint %}

## Scenario 2: Scheduled Upgrade and Deployment

A scheduled pipeline finds the updates, deploys them to Live, and commits them to your default branch. Nobody reviews the change. The scenario comes closest to automatic upgrades on projects that deploy with Git.

The pipeline runs these steps:

1. Runs Dependabot read-only and lists the available minor and patch updates.
2. Applies the updates to the working tree. When nothing changed, the pipeline stops.
3. Runs `dotnet publish` to build the website with the updates.
4. Uploads the artifact with `umbraco cloud artifacts create` and deploys it to Live with `umbraco cloud deployments create`.
5. Commits the updates to the default branch once the deployment succeeds. Your repository then matches what Live runs.

If the deployment fails, nothing is committed, and the next scheduled run tries again.

### What Your Pipeline Needs

* An update job, such as Dependabot, scoped to Umbraco packages and to minor and patch versions.
* A build that produces the artifact, and a step that uploads and deploys it to Live.
* The project ID and the CI/CD API key from the Cloud Portal, stored as pipeline secrets.
* Permission for the pipeline to push to the default branch, including past any branch protection.
* No manual approval on the Live deployment, so the scheduled run finishes unattended.
* A lock or concurrency rule, so the upgrade pipeline and your regular pipeline do not deploy at the same time.

For one way to put these together, see `auto-upgrade-deploy.yml` in sample 05.

{% hint style="warning" %}
A standard deployment restarts Live, and database migrations of the new version run on startup. Schedule the pipeline at a quiet time. Both CI systems use UTC for schedules.
{% endhint %}

## Choose a Scenario

The pull request scenario trades speed for control. The upgrade and deploy scenario trades control for speed. Use one of the two pipelines, not both, because they upgrade the same packages.

|                                 | Scenario 1: Pull request                                          | Scenario 2: Upgrade and deploy                                                                                                                        |
| ------------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Review before Live              | Yes, a person merges the pull request                             | No                                                                                                                                                    |
| Time until Live                 | Depends on when your team merges                                  | The scheduled run                                                                                                                                     |
| Runs your test suite and checks | Yes, through your regular pipeline (GitHub requires an App token) | Only what you add to the pipeline                                                                                                                     |
| Deploys through                 | Your regular deploy pipeline                                      | The upgrade pipeline                                                                                                                                  |
| Write access the pipeline needs | Create branches and pull requests                                 | Push to the default branch                                                                                                                            |
| Fits                            | Teams with review or change-approval requirements                 | Sites where a short outage after a bad release is acceptable and a fix forward is quick. You can compensate with [Rolling Updates](rolling-updates/). |

A minor or patch release can still change behavior, for example when your code uses internal Umbraco APIs. To lower the risk of the upgrade and deploy scenario:

* Deploy the same artifact to a test environment first, check it, and then deploy to Live.
* Add a smoke check after the deployment.
* Use the `cooldown` option in the Dependabot job, so only versions that have been out for a few days are proposed.

## Security Updates

On projects that deploy with Git, Umbraco Cloud can roll out a critical security patch at any time, also outside your upgrade windows. With Artifact Deployments, Umbraco Cloud cannot push a patch to your website.

A security patch reaches your website with the next scheduled run of your upgrade pipeline. In the pull request scenario, the patch reaches Live once your team merges the pull request.

{% hint style="warning" %}
You are responsible for keeping your project patched. When Umbraco announces a security release, run the upgrade pipeline manually instead of waiting for the schedule. Follow security announcements on [status.umbraco.io](https://status.umbraco.io/) and the [Umbraco CMS security advisories](https://github.com/umbraco/Umbraco-CMS/security/advisories).
{% endhint %}

Both pipelines can be run manually: `workflow_dispatch` on GitHub Actions, or **Run pipeline** on Azure Pipelines.

## Related Articles

* [Minor and Patch Upgrades](../../optimize-and-maintain-your-site/manage-product-upgrades/product-upgrades/minor-upgrades.md)
* [Major Upgrades](../../optimize-and-maintain-your-site/manage-product-upgrades/product-upgrades/major-upgrades.md)
* [Umbraco.Cloud.Samples on GitHub](https://github.com/umbraco/Umbraco.Cloud.Samples)
