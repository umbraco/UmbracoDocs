---
description: >-
  Deploy a new version of your website to a deployment slot and swap it live
  without downtime using Rolling Updates.
tags:
  - early-access
  - invite-only
---

# Rolling Updates

Rolling Updates let you deploy a new version of your website without taking the running site offline. Umbraco Cloud deploys your artifact to a separate deployment slot and warms it up. You can preview the new version and then swap it live.

This article covers how Rolling Updates work, how to enable them, and how to handle database migrations safely.

## What are Rolling Updates

With a standard deployment, Umbraco Cloud restarts your website, and visitors can see a short period of downtime. With Rolling Updates, the Live environment keeps serving visitors while the new version starts on a separate deployment slot.

A Rolling Update has four steps:

1. You deploy an artifact to the deployment slot.
2. Umbraco Cloud starts and warms up the new version on the slot.
3. You preview the new version on the slot URL.
4. You swap the slot with the Live environment. Traffic moves to the new version once the health check passes.

<figure><img src="../../../.gitbook/assets/rolling-updates-overview.gif" alt="Animation of a Rolling Update: the new version starts on the deployment slot next to the Live environment, both share the Live database, and traffic moves to the new version after the swap."><figcaption></figcaption></figure>

## When to use Rolling Updates

Use Rolling Updates when downtime during a deployment is not acceptable, and your changes are compatible with the version that is already running.

Rolling Updates are a good fit for:

* High-traffic websites, such as webshops and campaign sites, where a restart during deployment is not acceptable.
* Teams that deploy during business hours.
* Teams that deploy often, where restarts add up.
* Teams that want to check the new version against real data before visitors see it.
* Automated pipelines that check the deployment slot and then swap or reject the deployment.

Use a standard deployment instead for:

* Major upgrades of Umbraco CMS, Umbraco Forms, Umbraco Deploy, or Umbraco Commerce. See [Umbraco upgrades and package migrations](database-migrations.md#umbraco-upgrades-and-package-migrations).
* Custom database migrations that you cannot split into two phases. See [Run custom migrations in two phases](database-migrations.md#run-custom-migrations-in-two-phases).
* Websites with background jobs that are not distributed yet. See [Background jobs and scheduled tasks](https://docs.umbraco.com/umbraco-cms/extend-your-project/server-side-extensions/scheduling).

## Rolling Updates and load balancing

Load balancing and Rolling Updates solve different problems. Load balancing runs more instances of the same version of your website to share traffic. Rolling Updates run a new version on a deployment slot next to the Live environment, and then swap it live.

## Prerequisites

To use Rolling Updates, you need:

* The environment hosted on a Dedicated plan. Rolling Updates are set for each environment. For more information, see the [Dedicated Resources](../../../build-and-customize-your-solution/set-up-your-project/project-settings/dedicated-resources.md) article.
* Artifact Deployments. For more information, see the [Artifact Deployment Overview](../) article.
* The **Admin** role on the project.

## Enable Rolling Updates

1. Go to the project in the Umbraco Cloud Portal.
2. Go to **Deployments** > **Rolling Updates**.
3. Select the environment tab, for example **Live**.
4. Check that **Rolling Updates readiness** shows that all requirements pass. **Edit** is not available until they do.
5. Select **Edit**.
6. Turn on **Rolling Updates**.
7. Optional: Change the **Health check path** and the **Expected status codes**. For more information, see [Configure the health check](./#configure-the-health-check).
8. Select **Save**.

<figure><img src="../../../.gitbook/assets/rolling-updates-settings.png" alt="The Rolling Updates page under Deployments in the Cloud Portal, showing the readiness check, the health check path, and the expected status codes."><figcaption></figcaption></figure>

### Configure the health check

Before Umbraco Cloud swaps traffic to the new version, Umbraco Cloud sends requests to a health check path on the deployment slot. The swap only continues when the path returns an expected status code. The health check prevents a swap to an instance that is not working.

By default, the health check requests `/umbraco/api/health/ready` and expects `200 OK`. You can change the path to any path on your site.

| Setting                   | Description                                                                                | Default                     |
| ------------------------- | ------------------------------------------------------------------------------------------ | --------------------------- |
| **Health check path**     | The path Umbraco Cloud requests on the deployment slot.                                    | `/umbraco/api/health/ready` |
| **Expected status codes** | The HTTP status codes that count as healthy, separated by commas. For example: `200, 301`. | `200`                       |

To configure the health check:

1. Go to the project in the Umbraco Cloud Portal.
2. Go to **Deployments**.
3. Select **Rolling Updates**.
4. Enter the **Health check path**.
5. Enter the **Expected status codes**.
6. Select **Save**.

{% hint style="info" %}
Use a path that returns a successful response only when the website is ready. For example, a path that depends on the database connection gives a more reliable result than a static file.
{% endhint %}
