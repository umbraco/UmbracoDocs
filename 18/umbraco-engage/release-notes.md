---
description: Get an overview of the changes and fixes in each version of Umbraco Engage.
---

# Release Notes

This section summarizes the changes and fixes introduced in each version of Umbraco Engage. Each release includes a link to the [Engage issue tracker](https://github.com/umbraco/Umbraco.Engage.Issues/), where you can find a list of resolved issues. Individual issues are also linked for more details.

If there are any breaking changes or other issues to be aware of when upgrading, they are also noted here.

{% hint style="info" %}
If you are upgrading to a new major version, check the breaking changes in the [Version Specific Upgrade Notes](upgrading/version-specific-upgrade-notes.md) article.
{% endhint %}

## Release History

Below are the release notes for Umbraco Engage 18, detailing all changes in this version.

#### [18.3.2](https://www.nuget.org/packages/Umbraco.Engage/18.3.2) (December 18th 2026)

**Backoffice**

* Fixed page view goals with a regular expression trigger opening with the page picker and no pages after being transferred with Umbraco Deploy. They now open as regular expression goals with their pattern.
* Editors without access to the **Settings** section no longer see the **Edit Document Type** button on the **Personalization** tab and the A/B testing screens. Where it was the only action, a message asks them to contact an administrator ([Issue #129](https://github.com/umbraco/Umbraco.Engage.Issues/issues/129)).

**Database**

* Fixed the 18.3.1 upgrade step that corrects the session number on personalization scores timing out on sites with large amounts of analytics data. Engage disabled itself after the timeout, and the backoffice showed "Umbraco Engage is unavailable" on every start until the step was run by hand. The step is much faster on large databases and no longer has a command timeout. Sites stuck at this step complete the upgrade on their next start with 18.3.2. Sites that already got past it are not affected.

#### [18.3.1](https://www.nuget.org/packages/Umbraco.Engage/18.3.1) (December 10th 2026)

**Analytics and reporting**

* Fixed the analytics script failing to start on pages where a form's first input is not a direct child of the form, such as custom Umbraco Forms markup. The script threw a `NotFoundError` and the rest of the analytics setup did not run ([Issue #122](https://github.com/umbraco/Umbraco.Engage.Issues/issues/122)).
* The device lookup that runs for every tracked pageview now uses an indexed hash of the user agent instead of scanning the device table ([Issue #116](https://github.com/umbraco/Umbraco.Engage.Issues/issues/116)). A migration adds a persisted `useragentHash` column and index to `umbracoEngageAnalyticsDevice` and rebuilds the table once. On a large device table, this step can take some time on the first start after upgrading.
* Sped up reports that include subpages on large datasets. The per-page session data is now indexed by date, and sessions, visitors and entries are counted on a new `urlKey` column on the page dimension. The column is added and filled once at startup after upgrading.
* A reporting analytics query that the data cannot answer now returns a validation error (HTTP 400) that names the metric, dimension or filter, instead of a server error (HTTP 500).
* The **Segment insights** view in **Personalization** > **Insights** now reads from reporting data. Deleted segments are no longer listed, and the table shows the no-reporting-data message when reporting data has never been generated.
* Fixed IP filters, persona groups and customer journey groups failing after a single failed load, for example on a database timeout. IP filters failed until the site restarted, and the groups failed until the next save. The next request now tries again.

**A/B testing and personalization**

* Fixed a single page A/B test failing to save with "Exactly one page should be configured".
* An unnamed A/B test variant now blocks the save and shows a standard validation message. **Edit**, **CSS/JS** and **Preview** are disabled until the variant has a name.
* Completing an A/B test now refreshes the advice, the test list and the document, so a promoted winner is visible without a reload.
* Fixed session-based personalization score expiry. A score earned in session 1 never expired, and a score earned in a later session could expire at once. Groups set to never expire no longer drop their scores. Scores from goals and API calls are now stored with the visitor's current session instead of session 1. A migration corrects the session number on existing scores and locks.
* Fixed pages with personalized content returning an error until the site restarted after a single failed load of the applied personalizations, for example on a database timeout. The next request now tries again.
* Fixed the percentages in the A/B test scoring table showing 100 times too low, for example 0.51% instead of 51.34%.
* Completed A/B tests no longer leave the segment content of their variants on their pages, which slowed the document workspace on long-running sites. A migration removes this content for completed tests, then rebuilds the database cache for the document types of the cleaned pages. On a document type with many documents, this step can take some time on the first start after upgrading. The cleanup also runs after each site start, and the editor now sees a warning when the content cannot be removed on completing a test.
* A persona, a customer journey step, a persona group or a customer journey can no longer be deleted while a segment uses it. A dialog lists each segment and the item it uses. Previously the segment kept a rule that pointed at the deleted item and never matched again.
* The `Forced-Segment` header now only selects Engage personalization and A/B test segments. Any other value, including a segment that Engage does not own or a personalization segment on a license without Personalization, returns the default content and is recorded as the default segment on the pageview. See [Forced Segment](developers/headless/forced-segment.md).

**Cockpit**

* The Cockpit now shows only the panels that the user's permissions and the license allow. Data for features the license does not include is no longer sent to the browser.
* Fixed the Cockpit being added to the page twice when the Cockpit partial is also in the layout ([Issue #120](https://github.com/umbraco/Umbraco.Engage.Issues/issues/120)).
* Fixed **Open Cockpit** linking to the wrong host for a path-only domain such as `/fr`.
* Persona, customer journey step and variant names in the Cockpit are now always rendered as plain text.

**Backoffice**

* Fixed the **Analytics**, **A/B Tests** and **Personalization** tabs on a document not opening after split view was closed, until the page was reloaded. The tabs are now also visible while split view is open ([Issue #125](https://github.com/umbraco/Umbraco.Engage.Issues/issues/125)).

**Performance and memory**

* Fixed a memory leak where per-visitor A/B testing and tracking state was never removed, and A/B test assignments that could not be stored were retried forever ([Issue #117](https://github.com/umbraco/Umbraco.Engage.Issues/issues/117)). Idle visitors are now forgotten after the session length, and an assignment that cannot be stored is dropped with a warning in the log.
* Fixed pageview pings that do not belong to a stored pageview staying in memory until the site restarted. They now expire after five minutes.
* Engage now inserts its scripts directly into the response bytes instead of copying the whole page several times for each page view. This reduces large object heap allocations and garbage collection on large pages ([Issue #121](https://github.com/umbraco/Umbraco.Engage.Issues/issues/121)).
* Fixed the cleanup of orphaned page variants scanning the whole pageview table. A migration adds an index on `umbracoPageVariantId` to `umbracoEngageAnalyticsPageview`. On a large pageview table, this step can take some time on the first start after upgrading.

**Database**

* A fresh install and an upgraded database now end on the same schema. A migration gives system-named defaults, primary keys and foreign keys their standard names (`DF_<table>_<column>`, `PK_<table>`, `FK_<table>_<referenced table>`), replaces `('False')` defaults on bit columns with `(0)`, and drops `IX_<table>_key` indexes that a unique index on `key` already covers. No data is changed. A constraint that cannot be renamed is left alone with a warning in the log.
* The `CompleteAlignSchema.sql` script now also adds the `useragentHash` column and index to `umbracoEngageAnalyticsDevice`, and the `umbracoPageVariantId` index to `umbracoEngageAnalyticsPageview`, when the database does not have them yet.

**Developers**

* Request filters can now return their content from `IRequestFilter.GetInsertions`. The string-based `Filter` method still works, is marked as obsolete, and will be removed in Umbraco Engage 19.
* Added `ILicensedFeatureService.IsFeatureLicensed(LicenseFeature)`, so packages outside Engage can check whether a license feature is available.
* The A/B test archive, end and unschedule endpoints of the Management API now return a validation error (HTTP 400) when a required query parameter is missing. Previously the request ran with a default value, so archiving without `archived` un-archived the test.
* `IAbTestRepository.DeleteVariantPropertyData` and `IDbAbTestRepository.DeleteVariantPropertyData` now throw when the delete fails, instead of logging the error.
* The `realtime` option on analytics queries (`AnalyticsQueryBase.Realtime`) is marked as obsolete and deprecated in the Management API. Realtime analytics queries will be removed in Umbraco Engage 19. Behavior is unchanged in this release.
* New constructors that take the analytics configuration were added to the scoring, A/B test assignment and visitor ping services. The previous constructors still work and are marked as obsolete.

#### [18.3.0](https://www.nuget.org/packages/Umbraco.Engage/18.3.0) (November 17th 2026)

* Resolves security advisory [GHSA-gq5w-hprc-q59x](https://github.com/umbraco/Umbraco.Engage.Issues/security/advisories/GHSA-gq5w-hprc-q59x)
* Previously the Umbraco.Engage.Core package included its own copies of the Common, Data, Infrastructure and Web DLLs. These are now resolved as dependencies. Building after upgrading package references will ensure the stale Umbraco.Engage.Core DLL is removed.

**Analytics and reporting**

* Nightly reporting data generation is now spread across a time window. `DataGenerationTime` now defaults to empty. When it is empty, the processing server picks a random time between 01:00 and 05:00 in the reporting time zone. The server keeps that time across restarts.
* An explicit `DataGenerationTime` is now scheduled in the reporting time zone instead of the server time zone. The Reporting settings panel shows the resolved time, marked "(automatic)" when it was chosen automatically.
* After a restart, a missed automatic run for the current night runs once if it is still before 06:00 in the reporting time zone.
* Average columns in Analytics tables no longer show a total.
* Video playtime averages are now weighted by the number of plays.
* Fixed the Pageviews table being slow, or failing with a server error, on large datasets when "Include subpages" was selected.

**A/B testing and personalization**

* Previewing a personalization or an A/B test variant now shows the variant without a visitor cookie. Previously, the editor saw the default content unless the browser already had the Engage visitor cookie. Preview no longer creates a visitor cookie or profile.
* Fixed starting or scheduling a new A/B test saving a variant without a name. **Start** and **Schedule** are now offered only after the first save, and are refused while a variant has no name.
* Unscheduling a test now has its own endpoint (`POST ab-test/unschedule`), which returns a scheduled test to Draft and skips configuration validation. An unnamed variant or an inactive goal no longer blocks it.
* A variant can no longer be added to a test that has left Draft, and the name of a variant on such a test cannot be cleared.
* Starting or scheduling a single page test on a page whose document type does not vary by segment is now refused with a message about segmentation, in place of the variant name error.
* `AbTestValidator` has a new public constructor. The previous constructor still works and is marked as obsolete.

**Permissions**

* Access to the Engage backoffice API is now granted through Umbraco user group permission verbs, such as `Engage.Analytics.Read` and `Engage.AbTesting.Write`. A migration moves existing per-group settings to the new verbs.
* The Engage Cockpit now follows the user's access to the Engage section and the Read verbs of their user groups.

#### [18.3.0-rc2](https://www.nuget.org/packages/Umbraco.Engage/18.3.0) (November 5th 2026)

**Analytics and reporting**

* Removed the bot analytics table and chart prefabs. They requested a metric whose reporting table is never created or populated, so they could only fail. `FctPageviewBot` and `PageviewsBotMetricSqlDescriptor2` are marked as obsolete, and will be removed in Umbraco Engage 19.

**A/B testing and personalization**

* Fixed a stopped or completed A/B test not being savable when the test had a save validation error, such as an unnamed variant or an inactive goal. Ending a test now has its own endpoint (`POST ab-test/end`), which applies only the end state and the winner and skips configuration validation ([Issue #109](https://github.com/umbraco/Umbraco.Engage.Issues/issues/109)).
* Saving an A/B test now rejects an empty variant name, and the variant picker shows which variant needs a name. The first save of a new test is exempt.
* A test that is reverted to Stopped after a failed winner promotion now also loses its winner.
* `AbTestSaveHandler` now takes `AbTestCompletion` in its public constructor in place of the variant repository.
* Fixed headless pageviews being stored with segments the visitor only qualified for on later pageviews. Segments are now evaluated in the request, before the pageview is queued, as they are for a rendered pageview.
* The Visited pages segment rule now looks up the visited page keys once, instead of once for every configured page.

**Goals**

* Custom goal triggers (`TriggerGoal` and `TriggerGoalAsync`, by ID or key) now reject inactive, invalid or unknown goals with a warning. `TriggerGoalAsync(long)` returns `false` in that case.
* Implicit goal scoring now only loads rows for active, valid goals, and its cache is reset when goals are saved on every server. Persona and customer journey descriptions no longer report rules on inactive goals.
* `IGoalImplicitScoringRepository` has a new `ResetCache()` method with a default no-op body, so existing implementations are not broken.

**Tracking and consent**

* Fixed the original referrer being lost when a page is reloaded after a visitor grants consent. Call `umbracoEngage.analytics.consentGranted()` in place of your own reload. It stores the referrer in a short-lived `ue-consent-referrer` cookie, reloads the page, and the cookie is removed when it is read. The cookie value is only accepted when it is an absolute `http` or `https` URL of at most 2048 characters ([Issue #108](https://github.com/umbraco/Umbraco.Engage.Issues/issues/108)).

**Backoffice and platform**

* Fixed the browser tab title showing the raw localization key instead of "Engage" after a reload.

**Performance**

* The A/B test variant lookup for a visitor's first page request now uses a read-only database context without a transaction, and runs asynchronously. Request threads are no longer blocked on a transaction, and aborted requests are ignored while variants are assigned.
* Five request-time reads (sessions, visitors, bot versions, Cockpit authentication and referral groups) now use a read-only database context and make one round trip instead of three.

#### [18.3.0-rc1](https://www.nuget.org/packages/Umbraco.Engage/18.3.0) (October 29th 2026)

**Analytics and reporting**

* Fixed analytics tracking throwing an error on requests with a malformed or truncated form body. These requests are no longer treated as Umbraco surface actions ([Issue #112](https://github.com/umbraco/Umbraco.Engage.Issues/issues/112)).
* Fixed report date ranges being shifted when the reporting timezone is not UTC. A timezone ahead of UTC added an extra day at the end of the range, and one behind UTC added an extra day at the start. In comparison mode, the previous period also overlapped the primary one.
* Fixed the Realtime Visitors chart and table returning a server error over long date ranges on large databases. Paged tables now compute their rows once instead of repeating the aggregation for the row count, the page, and the totals.
* Added `Engage:Reporting:QueryCommandTimeout`, the time in seconds allowed for each analytics SQL command. The default is `120` and the minimum is `30`.
* Analytics queries are now cancelled when a page is reloaded or a tab is closed. The query endpoint returns HTTP 499 for an aborted request instead of HTTP 500.
* A chart or table whose query fails now shows an error with a retry button instead of a blank chart or "No data found".
* Realtime visitors are now dated by the start of their session. A session that crosses midnight counts on its start day only, and a session with no remaining pageviews is now counted.
* Combining the Sessions or Visitors metric with a page dimension now returns a validation error (HTTP 400) instead of a server error (HTTP 500). This affected the Sessions and Locations tabs on a document when report-data generation was disabled.
* A document's analytics tabs now request page-level data whenever they are opened on a content page, instead of depending on whether report-data generation is enabled. The empty state shows "No reporting data has been generated for this site yet." when no report data exists.
* Fixed the Search terms report failing with "Prefab is missing" when "Include subpages" was selected. The metric is now labeled "Search volume (with subpages)".
* Fixed the table staying on the previous scope when "Include subpages" changed after the chart had loaded.
* Fixed the totals strip showing "NaN% of total" or "Infinity% of total" when no total was available.
* Fixed overlapping star-schema generation runs not being skipped. Generation now uses an application lock.

**Analytics: visual redesign**

* Table URLs, share bars, and annotation accents now use a lighter accent color that stays readable in the dark theme.
* The page range in the table footer, for example "1-10 of 23", now sits next to the pager.

**A/B testing and personalization**

* The Engage segment preview app is now only used when the Personalization feature is licensed. Without it, Umbraco's own segment switcher is used, and opening a document preview no longer shows a Personalization license error ([Issue #113](https://github.com/umbraco/Umbraco.Engage.Issues/issues/113)).
* Added the ability to archive an A/B test. Running tests can't be selected for bulk actions.
* The A/B test list now has a grid view and a table view, with status tags, sorting, and filters.
* The A/B test list and test project workspace have been redesigned. The "New" status is now labeled "Draft", and tests are grouped by status.

**Headless**

* Headless segmentation and Delivery API calls can now pass the visitor's browser User-Agent in a `Visitor-User-Agent` header. Device segments now resolve from the visitor's browser instead of the server-side frontend's HTTP client.
* Segmentation and Delivery API calls no longer store segment rule results that apply only once, such as Device, in the visitor's profile. The results are stored by the tracked pageview instead.
* A tracked URL on a non-default port now keeps its port in the headless request host. Previously a pageview for `https://localhost:44367/` was stored against the default port and created a second page row. Existing rows are not migrated.

**Backoffice and platform**

* Updated `Umbraco.Licenses` to 18.0.4. This fixes a rare startup failure with the error "Unable to verify license for Umbraco.Engage. The details provided do not match the signature", caused by SQL Server `datetime` precision ([Issue #110](https://github.com/umbraco/Umbraco.Engage.Issues/issues/110)).
* Added `DataProcessing:ProfileBuildCommandTimeout`, the time in seconds allowed for the visitor profile build command. The default is `5`, so a slow profile query no longer holds a request for the 30 second SQL default.
* Added a generated appsettings JSON schema, `appsettings-schema.Umbraco.Engage.json`, which is shipped in the package. The Engage configuration options now have descriptions and default values in the schema, and `SessionCookieSameSite` lists its allowed values.
* Fixed the `AlignSchema` migration failing when both a legacy and an aligned database object name exist.
* The `FctSession.Page` and `FctSession.UmbracoPageVariant` members are marked as obsolete, and will be removed in Umbraco Engage 19. The database columns they referred to were never created.

#### [18.2.0](https://www.nuget.org/packages/Umbraco.Engage/18.2.0) (October 1st 2026)

**Analytics and reporting**

* Report tables, charts and the comparison view now page and search on the server instead of loading the whole report into the browser. Large reports open faster, and search now filters the entire report rather than only the rows already loaded.
* Column totals and each cell's "% of total" are now computed by the server against the whole report. These values stay accurate while paging or searching, instead of reflecting only the loaded page.
* Fixed the "contains" and "does not contain" filter operators in analytics queries, which generated invalid SQL and failed. "Contains" and "does not contain" are now rejected on visitor type, where a text search cannot match. "Does not contain" now includes rows with no value, and a blank filter value is treated as no filter.
* Combining the Users metric with a page or segment dimension now returns a validation error (HTTP 400) instead of a server error (HTTP 500). Filtering the Users metric by one is also rejected. Users are counted per visitor per day and carry no page or segment.

**Analytics: visual redesign**

* The chart and its data table are now combined into a single pane instead of two separate boxes.
* Annotations moved out of the chart into a compact popover in the pane header. The popover shows a bookmark icon, a count, and a list for creating or deleting annotations inline. Annotation markers are now pinned directly on the chart, and their tooltips appear only when the pointer is over the marker.
* Line/area and bar charts have been restyled to match the updated design. Legends label each series by its type or dimension instead of repeating the date range. Tooltip rows are named by series, and the value tooltip sits beside the hovered marker.
* Data tables have been restyled with a mini bar indicator per metric cell, colour-coded visitor-type rows, clearer "no results" messaging, and an improved loading state. Table headers, the totals strip, and row links have also been restyled.
* Comparison mode has been restyled. Table cells show a bar for the previous value and a delta chip (new, flat, up or down). Each total in the strip carries a delta chip. Charts draw the comparison period as a dashed line with a gain/loss band between the two lines. Stacked bar charts show the previous period as a grey total. Series colors match the colored dots in the table.
* Pagination footers now stay visible even when all rows fit on one page, showing a "1–10 of 14" style range. Two-row breakdown tables, for example New and Returning visitors, show no footer.
* The panel header and toolbar are more compact, with field labels hidden and a "Show rows" label on the page-size control.

**A/B testing and personalization**

* Deleting a segment that is still used by a personalization is now also blocked when the deletion arrives through Umbraco Deploy. The error names the personalizations that use the segment.

* All changes from 18.2.0 release candidates

#### [18.2.0-rc1](https://www.nuget.org/packages/Umbraco.Engage/18.2.0-rc1) (September 18th 2026)

**Analytics and reporting**

* Fixed installations with report-data generation disabled sometimes serving realtime results instead of reporting results. One case returned a 500 error on the backoffice start page.
* Fixed the "% change" column in comparison mode showing the wrong row's value after paging, searching, or sorting ([Issue #91](https://github.com/umbraco/Umbraco.Engage.Issues/issues/91)).
* Fixed the Location report's country-to-city drill-down throwing an error, and fixed drill-down tables (including Goals) not reloading correctly when moving between levels ([Issue #96](https://github.com/umbraco/Umbraco.Engage.Issues/issues/96)).
* Fixed a SQL syntax error that made the "Applied segment insights" report fail on every request.
* Fixed incorrect goal-completion and applied-segment reporting caused by stale references to columns removed in earlier key-column migrations.
* Hardened comparison-mode paging against malformed requests, such as an omitted paging block or a large page number. These could previously return rows in the wrong order or cause a server error.

**Heatmaps**

* Fixed heatmap rendering on invariant documents that have a defined culture/hostname, which previously requested heatmap data using the wrong culture ([Issue #97](https://github.com/umbraco/Umbraco.Engage.Issues/issues/97)).

**A/B testing and personalization**

* Added inline creation for Goals, Segments, and Projects, directly from their picker in the A/B test and personalization editors. A new goal, segment, or project can be created without leaving the workspace being edited.
* Deleting or stopping an A/B test, removing a single variant, or deleting a personalization now removes only the content it created. It no longer risks affecting unrelated content on other pages. A one-off migration cleans up any orphaned content left behind by earlier versions ([Issue #93](https://github.com/umbraco/Umbraco.Engage.Issues/issues/93)).
* Added the ability to copy a winning A/B test variant to the default (published) content. This can be done directly from the "select winner" dialog, with options to publish or save. The winner-selection and scoring-overview dialogs have also been streamlined.
* Restored a guard, lost between v13 and v17, that blocks deleting a segment still referenced by a personalization. It shows a dialog listing the personalizations using it ([Issue #106](https://github.com/umbraco/Umbraco.Engage.Issues/issues/106)).
* Fixed the Segments list "Applied" column always showing 0, caused by comparing the segment's GUID against a numeric ID that could never match. Segment usage is now counted correctly ([Issue #105](https://github.com/umbraco/Umbraco.Engage.Issues/issues/105)).

**Backoffice and platform**

* Fixed the Engage section crashing when duplicate user-group permission rows existed in the database; duplicate rows are also now prevented going forward.
* Fixed the Analytics and Profiles tabs sometimes being absent from the Engage section navigation on newer Umbraco CMS versions, with no error shown. The cause was a duplicate script load triggered by Umbraco CMS asset cache-busting ([Issue #101](https://github.com/umbraco/Umbraco.Engage.Issues/issues/101)). This also fixes the Suspicious Activity Profile ID panel hanging indefinitely on load, a symptom of the same issue ([Issue #104](https://github.com/umbraco/Umbraco.Engage.Issues/issues/104)).
* Added `Analytics:DataCollection:RequireAnalyticsPermissionForMemberTracking` (default `false`). When enabled, a pageview from a visitor without analytics consent is still recorded, but without their member identity attached.
* Fixed a migration that could silently record itself as completed even when it failed part-way through. This could leave a site stuck on an old schema after a failed upgrade. Two related legacy-format migrations were also tightened, so a genuine database error is no longer mistaken for "not applicable" and ignored.

#### [18.1.0](https://www.nuget.org/packages/Umbraco.Engage/18.1.0) (August 20th 2026)

* All changes from 18.1.0 release candidates

#### [18.1.0-rc](https://www.nuget.org/packages/Umbraco.Engage/18.1.0) (August 7th 2026)

**Upgrading**

* An incomplete database schema alignment no longer blocks the upgrade. In 18.0.0 the migration failed and the site did not start. Engage now starts, marks its schema unhealthy, disables its own runtime, and logs what still needs to be done. The site stays available while the alignment is completed.

**Previewing**

* Previewing A/B test variants now goes through Umbraco's native preview segment switcher, bringing it in line with how personalizations are previewed. Every test type can now be previewed, including the benchmark (control) variant, as can ContentType-scoped and MultiPage personalizations.
* The legacy `?EngagePreviewVariantId` and applied-personalization preview query string parameters have been removed, along with the endpoint that generated preview URLs from them. Any bookmarked or hand-built preview URLs relying on these parameters will no longer work.
* The `HasSegmentedPropertyContentTypes` endpoint has been removed. The backoffice now receives the Document Type key directly instead of asking the server about property variance.
* The A/B test variant picker now handles Umbraco variants that no longer exist, such as deleted or recycled pages. Preview is disabled for a test with no page variants or Document Types.
* Fixed the preview segment selector disappearing after switching culture and never reappearing.
* Fixed variant edit links silently losing their segment after any call made without one.
* Fixed the erroneous "Document Type does not support segmentation" warning shown when selecting an A/B test variant.
* Fixed the control group suppressing a personalized variant's CSS/JS in preview, even though the control group is deliberately ignored while previewing.
* The heatmap variant selector now drives the preview with a real Umbraco segment instead of legacy query string parameters.
* The heatmap preview session is correctly managed within the heatmap screen element lifecycle.
* Fixed the A/B test preview button doing nothing, and prevented a previewing visitor from falling into A/B test buckets.
* Fixed a 404 when editing a personalized variant on an invariant document, and resolved previewing on invariant documents.
* The Engage Cockpit is now suppressed while Umbraco's own preview is active.
* Improved the A/B test editing flow with prompts to save the test before previewing or modifying variants.

**Serving and content**

* Invariant A/B tests and personalizations are now applied on culture-specific pages. Culture matching previously tested for `null` rather than an empty string, so invariant configurations were skipped entirely. A `NormalizeInvariantCultureToNull` migration rewrites `culture = ''` to `NULL` across four configuration tables during upgrade.
  * **Behaviour change**: invariant A/B tests and personalizations that were previously inert will start serving variants after upgrading.
* Fixed the A/B variant segment placeholder only being created under the default culture. This prevented variants for other cultures being authored or served on multilingual sites.
* ContentType-scoped personalizations now appear on the Personalization tab. An integer ContentTypeId was being compared to a GUID, so they were never listed.
* Applied personalizations with an unresolvable node key no longer render a dead edit link or vanish from the Personalization tab.
* Document references in personalizations are no longer cached for the lifetime of the process. A deleted page now stops showing a dead link without needing a restart.
* The segment is now written to the analytics page variant table, so segmented traffic is attributed correctly.
* Segment options in the backoffice are now filtered to the A/B tests and personalizations configured for the document being edited or previewed. The CMS preview segment switcher is replaced with a document-scoped version.
* Editing a Single Page A/B test variant now opens the segment-scoped editor.
* Fixed Split URL test page selection, matching test pages by node id rather than row key.
* Fixed the Pageview goal picker storing a generated row identity instead of the Umbraco document key. This caused picked pages to show as "Not found" on reopen and the goal to never convert.
  * **Action required**: Pageview goals saved on 18.0.0 hold unrecoverable values and must have their pages re-picked after upgrading.

**Analytics and reporting**

* Custom event fields (category, action, label) are widened to 1000 characters. They were previously truncated to 50 characters silently.
* Fixed segment reporting charts showing stale or empty data when switching segments, and the percentage toggle not redrawing.
* Replaced a nested row scan with a hash lookup when merging analytics tables, resolving browser timeouts on large data sets.
* Lift vs Control now reports 0 rather than a misleading prognosis lift. This applies when a variant has no traffic, or when the control has no baseline visitors.
* Fixed filter mutation and redraw flicker in the analytics UI.

**Customer journeys and scoring**

* **Behaviour change**: the default minimum deviation for persona and customer journey scoring changed from 0 to 1. The value was previously written by hand at nine call sites and disagreed between them. It is applied when reading a group with no configured value, so no migration runs. A step that leads by no points no longer wins.

**Backoffice and platform**

* Downgrading a license no longer leaves functionality running. A/B testing and personalization are now gated on their respective licenses in the request pipeline, on both the rendered and headless page-view paths.
* Backoffice endpoints that touch the database are now gated when the Engage schema is unhealthy or migrations have failed. They return a `503 Service Unavailable` with a descriptive problem detail instead of throwing or returning nonsense. Configuration-only endpoints — including the main switch — stay reachable so Engage can be re-enabled.
* Added the ability to mark a visitor as a bot from the **Suspicious Activity** overview. The activity-type filter is shown only when more than one option is available.
* Fixed a `401` response on the Engage tab after a period of inactivity. The Engage backoffice client is now routed through the CMS `configureClient`.
* Added validation highlighting properties whose variance does not align with their Document Type's variance. This is a common cause of A/B test variants failing to save or serve.
* The create-segment endpoints are now GUID-driven, removing the integer-to-GUID mapping previously performed in the API.
* Bumped the **Umbraco.Licenses** dependency to 18.0.2. License product IDs are now matched case-insensitively, so a license configured under a differently-cased key still resolves.
* The data retention card now reports only the cleanup tasks that ran. The **Database Schema Status** health check wording is aligned with the reduced-mode card.
* Fixed the start-page schema warning text not aligning with the warning message.

#### [18.0.0](https://www.nuget.org/packages/Umbraco.Engage/18.0.0) (June 25th 2026)

Umbraco Engage 18 adds support for Umbraco CMS 18.

* Added support for Umbraco CMS 18.
* The database schema alignment introduced in 17.2.0 is now **enforced** when upgrading. If the alignment was not completed on your installation, the upgrade to Engage 18 is blocked at startup. A clear error explains how to complete the alignment before retrying. Fresh installs are unaffected.

See [version-specific-upgrade-notes.md](upgrading/version-specific-upgrade-notes.md "mention") for breaking changes and the required upgrade steps.
