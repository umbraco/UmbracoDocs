---
description: >-
  Plan database changes and Umbraco upgrades so the old and new versions of your
  website can share the database during a Rolling Update.
tags:
  - early-access
  - invite-only
---

# Managing Database Migrations

The deployment slot connects to the Live database, including while you preview the new version. During a Rolling Update, the old and new versions of your website share the same database.

Any migration that runs when the new version starts changes the database for the version that is still live. Visitors on the Live site use the migrated database before you swap.

{% hint style="warning" %}
Previewing a deployment slot is not isolated from Live. Database and content migrations run against the Live database as soon as the new version starts on the slot.
{% endhint %}

## Which changes are safe

Most day-to-day development work is safe to deploy with Rolling Updates. Code changes and additions to Document Types do not change the database in a way that breaks the running version.

| Change                                                        | Safe with Rolling Updates | Notes                                                                                                                                         |
| ------------------------------------------------------------- | ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Code changes (controllers, views, services, front-end assets) | Yes                       |                                                                                                                                               |
| Add a Document Type, property, or Data Type                   | Yes                       | Additions do not affect the running version.                                                                                                  |
| Umbraco CMS patch or minor upgrade                            | Yes                       |                                                                                                                                               |
| Add a custom table or nullable column                         | Yes                       |                                                                                                                                               |
| Rename or remove a custom column or table                     | No                        | Use a two-phase migration.                                                                                                                    |
| Change a custom column type                                   | No                        | Use a two-phase migration.                                                                                                                    |
| Umbraco CMS major upgrade                                     | No                        | Disable Rolling Updates first. See [Umbraco upgrades and package migrations](database-migrations.md#umbraco-upgrades-and-package-migrations). |
| Umbraco Forms, Deploy, or Commerce major upgrade              | No                        | Disable Rolling Updates first. See [Umbraco packages](database-migrations.md#umbraco-packages).                                               |

## Roll forward

Plan every deployment so you can roll forward. Make database changes that the currently running version can also work with. Fix problems with a new deployment instead of reverting the database.

## Run custom migrations in two phases

If your website runs custom database migrations, split each schema or data change into two phases. Each phase is a separate deployment. Two-phase migrations keep the database compatible with both the old and the new version of your code. Your website keeps running without downtime while both versions share the database.

The most common approach is expand-and-contract.

### Phase 1: Expand

Add the new structure without removing or changing anything the current version uses.

* Add new tables, columns, or indexes.
* Make new columns nullable or give them a default value.
* Deploy code that works with both the old and the new structure.
* Copy or sync data from the old structure to the new one, if needed.

### Phase 2: Contract

Remove the old structure once no running version depends on it.

1. Deploy code that only uses the new structure.
2. Swap the deployment slot and confirm the old version is no longer running.
3. In a later deployment, drop the obsolete columns, tables, or constraints.

### Example: rename a column

Renaming a column in one deployment breaks the version that is still live. Split the rename into two phases instead:

| Phase    | Deployment | Database change                                           | Code                                          |
| -------- | ---------- | --------------------------------------------------------- | --------------------------------------------- |
| Expand   | 1          | Add the new column and copy the data from the old column. | Reads from the new column and writes to both. |
| Contract | 2          | None.                                                     | Reads and writes the new column only.         |
| Contract | 3          | Drop the old column.                                      | No change.                                    |

## Umbraco upgrades and package migrations

Patch and minor upgrades of Umbraco CMS work with Rolling Updates.

Take extra care with major upgrades, especially those that include:

* Database schema migrations
* Content migrations that change data stored in the database

The upgraded version runs these migrations against the Live database when the new version starts on the deployment slot. The version still running on Live then uses a database the upgraded version has already changed.

The recommended approach for major upgrades is to disable Rolling Updates before you deploy. Only a single instance then runs against the shared database while the upgrade migrations run.

1. Disable Rolling Updates for the environment. See [Enable Rolling Updates](./#enable-rolling-updates).
2. Deploy the major upgrade with a standard deployment.
3. Confirm the upgrade completed and the website runs as expected.
4. Enable Rolling Updates again.

{% hint style="warning" %}
A standard deployment restarts the website. Plan major upgrades during a low-traffic window.
{% endhint %}

### Umbraco packages

Major upgrades of Umbraco Forms, Umbraco Deploy, and Umbraco Commerce can contain breaking schema changes. Follow the same steps as for a major Umbraco CMS upgrade.

Umbraco packages follow the same major version as Umbraco CMS. When you upgrade Umbraco CMS to a new major version, you also upgrade the packages to the same major version. Upgrade them together in the same deployment with Rolling Updates disabled.
