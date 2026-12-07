---
description: >-
  Version-specific documentation for upgrading to new major versions of Umbraco
  Engage.
---

# Version specific Upgrade Notes

This article provides specific upgrade instructions and breaking changes introduced when migrating to major version 19 of Umbraco Engage.

{% hint style="info" %}
When upgrading to a new minor or patch version, learn about the changes in the [Release Notes](../release-notes.md) article.
{% endhint %}

## Breaking changes

### 19.0.0

#### Upgrading from 19.0.0-rc2

This applies only to a database that has run Umbraco Engage 19.0.0-rc2. A site that upgrades from Engage 17, Engage 18, or 19.0.0-rc1 does not need this step.

Three database migrations were added to Engage 19 after 19.0.0-rc2, at a position in the migration plan that an rc2 database has already passed. They do not run on that database by themselves. Without them, Engage 19.0.0 logs "Engage schema readiness check failed" at startup, and Engage is disabled. The site itself keeps running.

To run the missing migrations, set the Engage migration state back before you start the site on 19.0.0:

1. Back up the Umbraco database and the Engage database.
2. Stop the site.
3. Run this statement against the Umbraco database:

```sql
UPDATE umbracoKeyValue
SET [value] = '{6d6f4ef4-9756-4fbf-80c1-84415264a1fb}'
WHERE [key] = 'Umbraco.Core.Upgrader.State+Umbraco.Engage'
  AND [value] IN (
    '{b3c1e689-96fd-4302-a3c5-77f6473e3175}',
    '{f20a2b44-ffa9-4606-8dd9-ff26f3ef48db}'
  );
```

4. Start the site on 19.0.0. Engage runs the missing migrations and the migrations after them.

The statement changes nothing on a database that never ran 19.0.0-rc2. If you already started the rc2 site on 19.0.0, the same steps apply.

{% hint style="info" %}
One of the missing migrations adds a column to the device table and rebuilds the table. On a large database, the first start can take longer than usual.
{% endhint %}

#### Engage 19 upgrades only from Engage 17 or 18

Engage 19 upgrades a database only from Engage 17 or Engage 18. Upgrade a site on Engage 13 or Engage 16 to the latest Engage 17 first, then to Engage 19. A uMarketingSuite site follows the [Migrate from uMarketingSuite](migrate-from-umarketingsuite.md) article first.

Engage 19 refuses a database in either of these states. Startup fails with an error, and Engage leaves the database unchanged:

* **An older or unknown Engage migration state.** The error starts with "Umbraco Engage 19 cannot migrate this database from migration state" and names the stored state. Start the site on the latest Engage 17 or 18 until its upgrade finishes, then upgrade to Engage 19.
* **Engage tables with no Engage migration state.** The error starts with "This database holds Umbraco Engage tables but no Umbraco Engage migration state". Engage cannot tell which version created the tables, so it does not install over them. Restore the `Umbraco.Core.Upgrader.State+Umbraco.Engage` row in the `umbracoKeyValue` table from the site's Umbraco database, then restart.

If the same start also upgraded Umbraco CMS, the CMS changes have already been applied when Engage refuses.

The uMarketingSuite migration scripts are no longer part of Engage 19.

{% hint style="info" %}
The upgrade adds a column and an index to the device table, and an index to the pageview table. On a large database, the first start on Engage 19 can take longer than usual.
{% endhint %}

#### Database schema alignment must be complete

Engage 19 checks at startup that the database schema alignment introduced in 17.2.0 is complete. If the `CompleteAlignSchema.sql` script has not been run, the site keeps running, but Engage is disabled until the alignment is complete.

Follow the [Schema Alignment Guide](schema-alignment-guide.md) to complete the alignment before you upgrade.

#### Reporting data must be regenerated after the upgrade

This applies to a site that reaches Engage 19 without a reporting run on the latest Engage 17 or 18 first. An example is a site that moves from Engage 13 through Engage 17 to Engage 19 in one maintenance window. A site that has generated reporting data at least once on the latest Engage 17 or 18 is not affected.

The reporting tables are rebuilt by reporting data generation, not by the upgrade. Until the first generation after the upgrade, they keep the structure of the version that last generated them. In that state, some charts in **Analytics** fail to load with an error, and the log shows an `Invalid object name` or `Invalid column name` error for a table that starts with `umbracoEngageReporting`.

The next nightly reporting run fixes this by itself. To fix it sooner, [generate the reporting data manually](../installation/installation.md#the-first-run). Regenerating can slow the site down while it runs, so do it at a quiet time on a production site.

#### The Visitors screens read reporting data

The **Visitors** screens in **Analytics** now read from the reporting data instead of live data:

* The screens no longer update live. They show data up to the last reporting run, so later visits appear after the next run.
* Some numbers can be lower after the upgrade, such as page sessions and page visitors. They are now counted correctly. Previously, repeat page views were included, and a visitor seen on two days was counted twice.
* A returning visitor whose first session was removed by data cleanup is now shown as returning instead of new.

#### Realtime mode is removed from analytics queries

Analytics queries now always read the reporting tables.

**API**

* `POST analytics/query` with `realtime: true` returns a `400` response. Without `realtime`, or with `false`, the answer is unchanged.
* A query that uses a dimension that only existed for realtime data returns a `400` response. This includes the date-part dimensions such as `hour`, `day`, `week`, and `month`, and `pagePath`, `referralPath`, `fullReferrer`, `operatingSystem`, `abTest`, and `abTestVariant`.
* Rendered segments has its own endpoint, `POST analytics/rendered-segments`. The Segment insights tab on a content node uses `POST analytics/segment-insights`. Both take the same body as `analytics/query`.

**.NET**

* `AnalyticsQueryBase.Realtime`, `IDimensionSqlDescriptor.Realtime`, and `MetricSqlDescriptor.Realtime` are removed.
* The descriptor classes in the `Query.Descriptors.Dimensions.RealTime` and `Query.Descriptors.Metrics.RealTime` namespaces are removed.
* Delete a custom descriptor that returned `true` for `Realtime`. Only one descriptor can be registered per dimension or metric, and a second one makes analytics queries fail. Remove the `Realtime` member from any other custom descriptor.
* The screens that need live data read it through the new `IRealtimeAnalyticsLookupService`. `AnalyticsQueryService`, `AbTestViableVisitorThresholdCalculator`, and `GetAllGoalController` have new constructor parameters. Resolve these classes through dependency injection.

**Backoffice client**

* `UePrefabEntityBase.realtime` and the `realtime` state of `UeAnalyticsViewBaseElement` are removed.
* The `referralpaths` and `referrals` table prefabs are removed. The `referrals` chart prefab stays.

#### Service registration

Engage no longer registers its services by attribute scanning. Each package now has one public composer and one `IUmbracoBuilder` extension method:

| Package | Composer | Extension method |
| --- | --- | --- |
| Common | `UmbracoEngageCommonComposer` | `AddUmbracoEngageCommon()` |
| Data | `UmbracoEngageDataComposer` | `AddUmbracoEngageData()` |
| Infrastructure | `UmbracoEngageInfrastructureComposer` | `AddUmbracoEngageInfrastructure()` |
| Web | `UmbracoEngageWebComposer` | `AddUmbracoEngageWeb()` |
| Headless | `UmbracoEngageHeadlessComposer` | `AddUmbracoEngageHeadless()` |

If your site replaces a service that Engage registers, your composer must run after the composer of the package that registers it. Add `[ComposeAfter(typeof(UmbracoEngageInfrastructureComposer))]`, for example, to replace `IModulePermissions` or `IRawPageviewLocationExtractor`.

The following are removed:

* The attributes `RegisterServiceAttribute`, `RegisterUniqueServiceAttribute`, `RegisterComponentAttribute`, and `RegisterServiceBaseAttribute`, and the `ServiceDefinition` and `UmbracoEngageApplicationComposer` classes.
* The per-feature composers that were public in Engage 18, such as `AnalyticsComposer`, `ConfigurationComposer`, `SegmentComposer`, `TrafficFilterComposer`, and `ManagementApiComposer`. `UmbracoEngageDeployComposer` stays.

If your own code used an Engage registration attribute, register the service in your own composer instead.

#### Migration classes moved

The public migration step classes moved from the `Umbraco.Engage.Web.Migrations` namespace to `Umbraco.Engage.Web.Migrations.Install` or `Umbraco.Engage.Web.Migrations.Upgrade`. The steps that upgraded a database from a version before Engage 17 are removed, such as `CreateInitialTables`. If your code references a migration step class, update the `using` directive or remove the reference.

#### A persona or customer journey step in use cannot be deleted

A persona, a customer journey step, or one of their groups can no longer be deleted while a segment rule uses it. The backoffice shows a dialog that lists each segment and the item it uses. The API refuses the save or delete with a `409` response. Remove the rule from the segment first.

#### Engage segments no longer come from the CMS segment service

Engage no longer implements the CMS `ISegmentService`. Umbraco CMS 19 no longer limits segments by culture, so Engage supplies the cultures itself. The default CMS implementation returns an empty list for `GET /segment`, so the CMS never serves Engage segments.

Engage now adds its segments to the document workspace through its own front-end segment provider. The provider reads them through two services:

| Purpose | Service | Returns |
| --- | --- | --- |
| Segments to edit | `IEditableSegmentService` | Only the segments Engage serves. |
| Segments to preview | `IPreviewableSegmentService` | Segments to preview, including segments that only apply CSS or JavaScript. |

If your code uses `SegmentService` directly, or resolves Engage's implementation through `ISegmentService`, switch to one of these services. Both return `EngageSegment`, which includes the cultures the segment applies to.

`IPreviewableSegmentService` now has a single member, `GetPagedPreviewableSegmentsAsync`. The following are removed:

* `GetPagedPreviewableSegmentsForDocumentAsync`
* `GetPagedPreviewableSegmentsWithCulturesForDocumentAsync`
* `PreviewableSegment`
* `PreviewableSegmentDto`

#### Database command timeout no longer falls back to `Connect Timeout`

Umbraco CMS 19 no longer uses the `Connect Timeout` connection string value as the command timeout. If you set `Connect Timeout` to give long Engage queries more time, set `Command Timeout` in the connection string or `Umbraco:CMS:Global:DatabaseCommandTimeout` instead.

#### Access to the Engage API now requires user group permissions

Engage now checks Umbraco user group permission verbs on the server, such as `Engage.Analytics.Read` and `Engage.AbTesting.Write`.

A migration moves the settings from the previous per-group permissions table to the new verbs. A user group that previously had no saved Engage permissions will be granted all permissions. This matches previous versions, which defaulted to open access.

After you upgrade, check that your user groups have the access you expect.

The previous permission classes are removed: `IUserGroupPermissionService`, `IUserGroupPermissionRepository`, `UserGroupPermission`, `IUserGroupPermissionDtoMapper`, and `UserGroupPermissionDto`. The user group permission endpoints are also removed.

#### The Cockpit is rebuilt

The Engage Cockpit has been rewritten with Lit and no longer uses Vue. It follows the user's access to the Engage section and the Read verbs of their user groups.

The Cockpit segment classes are removed: `ICockpitSegmentRuleFactory`, `DefaultCockpitSegmentRuleFactory`, and `CockpitSegment`. To add a segment rule, register a `cockpitSegmentRuleProvider` extension instead.

#### Reporting generation time

`Engage:Reporting:DataGenerationTime` now defaults to empty instead of `04:00`. When it is empty, Engage picks a random time between 01:00 and 05:00 in the reporting time zone and keeps it across restarts. If you set the value explicitly, it is now scheduled in the reporting time zone instead of the server time zone. If your server and reporting time zones differ, check that the time is still what you want.

#### Legacy segment names are removed

Engage no longer supports the legacy `umarketingsuite_` segment names. The `Engage:Settings:UseLegacySegmentNames` setting is removed.

A migration renames the legacy segments in the Umbraco database and the Engage database:

| Legacy name | New name |
| --- | --- |
| `umarketingsuite_ab-testing_<id>` | `engage_ab-testing_<id>` |
| `umarketingsuite_personalization_<id>` | `engage_personalization_<id>` |

{% hint style="warning" %}
Back up your databases before you upgrade. When a property has both a legacy value and an Engage value, the migration keeps the Engage value and deletes the legacy value.

The migration does not read `Engage:Settings:UseLegacySegmentNames`. It keeps the Engage value whatever the setting was, so you can remove the setting from your configuration before or after the upgrade.
{% endhint %}

After you upgrade:

* Check the variants of a site that had `UseLegacySegmentNames` set to `true` and also holds Engage values for the same properties. The legacy value was the live one, and it is the one deleted. Correct any stale value in the backoffice.
* Check the variants of a site that switched from legacy names to Engage names. A legacy value with no Engage value for the same property is renamed and becomes the variant's value.
* Rebuild the content search index. The index holds field names built from the old segment names.
* Rebuild the published cache manually if segment variants do not render.
* Update headless front ends that send or store a legacy segment name. Engage still maps a legacy name in the `Forced-Segment` header to the Engage name. Legacy names used anywhere else are not mapped.

On a site with more than one server, upgrade one server first.

`IAbTestingSegmentNameProvider`, `IPersonalizationSegmentNameProvider`, and their implementations are removed. The segment prefixes are now in the `Umbraco.Engage.Common.Segments.SegmentNames` class. The constructors that took a segment name provider no longer take one.

**Umbraco Deploy archives exported before Engage 19**

Importing an Umbraco Deploy archive that was exported before Engage 19 renames the legacy segment names in document property values, as the migration does. This applies to the draft and the published version.

* The rename runs on an archive import, and when Deploy reads `.uda` files from disk. It does not run on a transfer or a restore between two environments.
* The import does not translate the IDs inside the segment names between sites. A renamed value belongs to the right A/B test variant or personalization only when the IDs are the same on both sites. An example is a target database that began as a copy of the source.
* When a property has both a legacy value and an Engage value for the same ID, the import keeps the Engage value. It logs one warning per import that lists the affected documents and properties.
* An archive exported from an Engage 19 pre-release is not changed, even if that site still used legacy names.

#### Segment content of completed A/B tests is removed

A migration removes the variant content that completed A/B tests left behind on their pages. A completed test no longer uses this content, so the pages and the winning content are not affected.

From Engage 19, when the variant content cannot be removed as a test completes, the editor sees a warning and the test still completes.

#### Member tracking requires analytics permission by default

`Engage:Analytics:DataCollection:RequireAnalyticsPermissionForMemberTracking` now defaults to `true`. A logged-in member is attached to a pageview only when `IModulePermissions.AnalyticsIsAllowed` returns `true` for the request. Other requests are still tracked as an anonymous visitor.

Set the value to `false` to keep the behavior of Engage 18.

#### Request filters return insertions

`IRequestFilter.Filter` is removed, so a filter can no longer rewrite the whole page as a string. A custom filter must implement `IRequestFilter.GetInsertions` and return `ContentInsertion` values. Each value places content before the closing `</head>` or `</body>` tag.

The `ModifyHttpResponseBodyAsync` delegate is also removed. Engage now modifies only `text/html` responses instead of every `text/*` response.

#### Segmented properties inside blocks

Engage now finds segmented properties inside blocks. The constructors of `UmbracoSegmentService`, `HasSegmentedPropertyContentTypesController`, and `AbTestUmbracoPageVariantDtoMapper` take new parameters. Resolve these classes through dependency injection.

`IUmbracoSegmentService.CreateSegment` now returns `Success` for a page with segmented properties only inside blocks. Previously, the method returned `NoSegmentedProperties`.

#### Interface members without a default implementation

Engage interface members no longer have a default implementation. If you implement an Engage interface, such as `IGoalService`, `IPersonaService`, `ICustomerJourneyService`, or `IAnalyticsQueryService`, you must implement every member.

#### Removed members and classes

The following members and classes were marked obsolete in earlier versions and are now removed:

| Removed | Replacement |
| --- | --- |
| `FctSession.Page` and `FctSession.UmbracoPageVariant` | None. The database columns were never created. |
| `HttpContextRawPageviewExtractor` constructor without all parameters | Use the constructor that takes all parameters. |
| `IMigrationPlanExecuter.ExecuteAsync(MigrationPlan, bool ignoreExceptions)` | Use `ExecuteAsync(MigrationPlan)`. Migration failures always throw `EngageMigrationFailedException`. |
| `IAbTestVisitorToVariantManager.AssignAllVariantsForVisitor` | Use `AssignAllVariantsForVisitorAsync`. |
| `FctPageviewBot` and the bot pageview reporting metric | None. Bot pageview reporting isn't supported and its table is never created. |
| `AnalyticsDataCleanupConfiguration.StartAfterSeconds` and `IntervalInSeconds` | Use `FirstRunTime` or `StartupDelay`, and `Interval`. |
| `AnalyticsDataCleanupConfiguration.NumberOfRows` | None. The value is no longer used. |
| `AnalyticsQuery.Page` and `AnalyticsQuery.PageSize` | Use `Paging`. |
| `UmbracoUser.Id` | Use `Key`. |
| The integer ID methods on `IPersonaDeleteHandler` and `ICustomerJourneyDeleteHandler` | Use the methods that take a key. |
| `ITrafficFilterCalculator.IsFiltered` | None. The method was unused. |
| `EnableDocumentTypeSegmentationServerVariablesParsingNotificationHandler` and its composer | None. Umbraco CMS 19 no longer publishes the notification. |

Other constructor overloads that were kept for compatibility are also removed, including those on `StarGenerationBackgroundJob`, `ConfigurationController`, `HeadlessHttpContext`, `AbTestProject`, `AbTestHealthService`, `AbTestProjectConnector`, and `SegmentService`. Use the overloads that take all parameters.

If you have custom code that uses any of these, compile against Engage 19 and fix the errors the compiler reports.

#### Chart code removed from the backoffice client

If you extend the Engage backoffice with your own TypeScript, the old Engage chart code and its Chart.js build are removed. Every chart now uses the Umbraco Analytics UI components. The following no longer exist:

* `ue-chart` (`UeAnalyticsChartElement`), `ue-bar-chart`, `UeChartElement`, `UeChartBaseElement`, `UeChartTooltipDefaults`, and the `UeBarChartData` type.
* `UeChartDatasetGeneratorController` and `UeChartSettingsGeneratorController`.
* The `@umbraco-engage/backoffice/chartjs` entry, and the `chart.js` and `chartjs-plugin-annotation` dependencies.
* The `look` field of `UeChartConfig` and the `UeChartLook` type. The chart type is now `"line"` or `"bar"`.

The following are also removed from the `@umbraco-engage/backoffice/analytics` entry:

* The edit annotation modal: `ENGAGE_EDIT_ANNOTATION_MODAL`, `ENGAGE_EDIT_ANNOTATION_MODAL_ALIAS`, `UeEditAnnotationModalData`, `UeEditAnnotationModalValue`, the `ue-edit-annotation-modal` element, and the `engage_analytics_createAnnotation` and `engage_analytics_editAnnotation` localization keys.
* The `state` and `county` levels of the `drilldown` on the `ue-analytics-locations` element. It now holds only `country` and `city`.
* `UeChartConfig.page` and `UeChartConfig.pageSize`.

Use `ue-analytics-time-chart` for time charts, and `@umbraco/analytics-ui/external/chart.js` for a custom chart.

Refer to the [Umbraco Analytics UI Storybook](https://umbraco.github.io/Umbraco.Analytics.UI) for examples and documentation.
