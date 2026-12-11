---
description: >-
  A step-by-step checklist for moving your Umbraco UI Builder collections from
  the NPoco repository to the Entity Framework Core repository.
---

# Migrate from NPoco to Entity Framework Core

Umbraco UI Builder 19 uses Entity Framework Core (EF Core) as its default repository. The NPoco repository is obsolete and is scheduled for removal in Umbraco UI Builder 21.

This article is a checklist for moving a site to EF Core. Each step links to the article with the full details. For every change in version 19, see the [Version Specific Upgrade Notes](version-specific.md#version-19).

{% hint style="warning" %}

Before you start, take a complete backup of your site and database.

{% endhint %}

## Who Needs to Migrate

The steps in this article apply to collections that use the default repository. A collection uses the default repository when it does not set a custom repository with `SetRepositoryType()`.

Collections with a custom repository keep using that repository after the upgrade. Steps 7 and 8 cover custom repositories.

Most collections keep working on EF Core without changes. The EF Core repository reads your existing NPoco attributes, and the fluent collection API is unchanged.

## Step 1: Upgrade and Decide When to Switch

Upgrade the package as described in the [Upgrading Umbraco UI Builder](upgrade.md) article. After the upgrade, your collections run on EF Core.

If you need more time, keep the NPoco repository while you work through this checklist. Set `UseEFCore` to `false` in `appsettings.json`:

{% code title="appsettings.json" %}
```json
{
  "Umbraco": {
    "UIBuilder": {
      "FeatureManagement": {
        "UseEFCore": false
      }
    }
  }
}
```
{% endcode %}

The setting is read once, when the site starts. Restart the site after you change the value.

For more information, see the [Falling Back to NPoco](../advanced/efcore-repositories.md#falling-back-to-npoco) section.

{% hint style="info" %}

The recommended approach is to keep `UseEFCore` at its default in a development environment. Some startup checks in Step 2 only run for collections on EF Core.

{% endhint %}

## Step 2: Read the Startup Log

When the site starts, Umbraco UI Builder checks your configuration and logs what needs attention. Start the site in a development environment and look for these entries:

| Log entry | Level | What to do |
| --- | --- | --- |
| An entity type is mapped with NPoco attributes | Warning | Add .NET data annotations. See Step 3. |
| Handlers are registered for `SqlQueryBuildingNotification` or `SqlQueryBuiltNotification` | Warning | Move the handlers. See Step 4. |
| A collection cannot be mapped by EF Core | Error | Fix the mapping. See Step 3. |
| The site uses the NPoco default repository | Warning | Remove the setting once you finish this checklist. See Step 9. |

The NPoco attribute warning is logged on both repositories. The other checks only cover collections that run on EF Core.

## Step 3: Add .NET Data Annotations to Your Models

The EF Core repository reads NPoco attributes such as `[TableName]`, `[PrimaryKey]`, `[Column]`, and `[Ignore]`. NPoco is scheduled for removal, so add the matching .NET data annotations now.

1. Add each .NET data annotation next to the NPoco attribute it replaces. The startup warning names the annotation to add.
2. Keep the NPoco attributes until the collection runs on EF Core. The NPoco repository reads only its own attributes.
3. For relationships, indexes, column types, or anything an attribute cannot express, use the `ConfigureEFCore()` method on the collection.
4. Restart the site and check that the warnings and mapping errors are gone.

For the attribute table, an example model, and the `ConfigureEFCore()` method, see the [Mapping Your Entity Models](../advanced/efcore-repositories.md#mapping-your-entity-models) section.

## Step 4: Move Your Query Notification Handlers

Handlers for `SqlQueryBuildingNotification` and `SqlQueryBuiltNotification` do not run for collections on EF Core.

1. Change each handler to `EFCoreQueryBuildingNotification` or `EFCoreQueryBuiltNotification`.
2. Replace changes to the NPoco `Sql` object with changes to the `Query`, `WhereClause`, or `OrderBy` members.
3. Update the registration in your composer.

For a before and after example, see the [Moving From the NPoco Query Notifications](../advanced/efcore-events.md#moving-from-the-npoco-query-notifications) section.

Handlers for `EntitySavingNotification`, `EntitySavedNotification`, `EntityDeletingNotification`, and `EntityDeletedNotification` keep working on both repositories.

## Step 5: Check Your Filters and Queries

Filters, data views, cards, searches, and filter options return the same rows on EF Core as on NPoco. Check your configuration for these exceptions:

* Replace any use of `SqlText`. EF Core cannot run raw SQL in a filter, and the collection fails with an error that names it.
* Check any negated empty `SqlIn`, such as `!emptyIds.SqlIn(x.Id)`. On EF Core, it matches every row. On NPoco, it matches no rows.
* Check filter values that read another property of the entity. The value passed to a query helper must be known before the query runs.

For more information, see the [How Queries Behave on EF Core](../advanced/efcore-repositories.md#how-queries-behave-on-ef-core) section.

## Step 6: Check Dates, Decimals, and Transactions

The EF Core repository handles these cases the same way as the NPoco repository. Check them if your site depends on the details.

* On SQL Server, `DateTime` values are read back as UTC.
* On SQL Server, a `decimal` property without a configured precision keeps the precision of its value.
* A collection on the Umbraco database joins the ambient Umbraco scope and rolls back with it.
* To commit a collection on its own, call `DisableUmbracoScopeSharing()` on its configuration.

For more information, see the [Data Types](../advanced/efcore-repositories.md#data-types) section and the [Transactions and the Umbraco Scope](../collections/the-basics.md#transactions-and-the-umbraco-scope) section.

## Step 7: Update Your Custom Repositories

The synchronous repository APIs are removed in version 19. Every custom repository must implement the `*ImplAsync` methods.

1. Delete the synchronous `*Impl` overrides, and implement the `*ImplAsync` methods. See the [Async APIs](../advanced/async-apis.md) article.
2. For a repository that inherits from `EFCoreRepository<TEntity, TId>`, use the constructor that takes only the `RepositoryContext`. The constructor that also takes a `UIBuilderDbContext` is obsolete.
3. Replace a `DeleteRelationAsync` override with a `DeleteRelationImplAsync` override.

For the full list of changes, see the [Custom EF Core Repositories](version-specific.md#custom-ef-core-repositories) section of the upgrade notes.

## Step 8: Move NPoco-Based Custom Repositories to EF Core

A custom repository that inherits from `Repository<TEntity, TId>` and queries through NPoco keeps working in version 19. Plan to move it before NPoco is removed.

To move it, inherit from `EFCoreRepository<TEntity, TId>` instead. The base class handles scoping, rollback, change tracking, and filter rewriting for you.

For a full example, see the [Custom EF Core Repositories](../advanced/custom-efcore-repositories.md) article.

## Step 9: Switch to EF Core and Test

1. Remove the `UseEFCore` setting from `appsettings.json`, or set it to `true`.
2. Restart the site.
3. Check the startup log for the entries listed in Step 2.
4. Open each collection in the backoffice. List, filter, search, create, edit, and delete an entity.
5. Test related collections, imports, exports, and any custom actions.

Repeat the test in each environment before you deploy to production.

## Step 10: Prepare for Umbraco UI Builder 21

These items are scheduled for removal in Umbraco UI Builder 21. Remove your dependencies on them once your collections run on EF Core:

* The NPoco repository and the `UseEFCore` setting.
* The NPoco attributes on your models. Keep the .NET data annotations.
* `SqlQueryBuildingNotification`, `SqlQueryBuiltNotification`, and `DatabaseCreatedNotification`.
* `IDatabaseFactory` and `IUIBuilderDbContextAccessor`.
* The obsolete `EFCoreRepository` constructor that takes a `UIBuilderDbContext`.

Custom tables created with NPoco migrations also need to move. Create new tables with EF Core migrations. For the setup, see [Creating Custom Database Tables with Entity Framework](https://docs.umbraco.com/umbraco-cms/extend-your-project/tutorials/getting-started-with-entity-framework-core).
