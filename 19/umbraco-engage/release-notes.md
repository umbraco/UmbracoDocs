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

Below are the release notes for Umbraco Engage 19, detailing all changes in this version.

#### [19.0.0](https://www.nuget.org/packages/Umbraco.Engage/19.0.0) (December 10th 2026)

See [version-specific-upgrade-notes.md](upgrading/version-specific-upgrade-notes.md "mention") for breaking changes.

{% hint style="warning" %}
**Upgrading from 19.0.0-rc2:** a database that has run 19.0.0-rc2 needs a manual step before the site starts on 19.0.0. Without it, Engage is disabled after the upgrade. See [Upgrading from 19.0.0-rc2](upgrading/version-specific-upgrade-notes.md#upgrading-from-19.0.0-rc2). Sites that upgrade from Engage 17, Engage 18, or 19.0.0-rc1 are not affected.
{% endhint %}

The changes below were made after 19.0.0-rc2.

**Upgrading**

* Engage 19 now upgrades only from Engage 17 or Engage 18. A database on an older Engage version is refused at startup and is left unchanged. See [Engage 19 upgrades only from Engage 17 or 18](upgrading/version-specific-upgrade-notes.md#engage-19-upgrades-only-from-engage-17-or-18).
* A fresh install and an upgraded database with a completed schema alignment now end on the same database schema.
* A migration removes the segment content that completed A/B tests left behind on their pages.
* A migration adds an index for the device lookup and an index on the pageview table. On a large database, the first start can take longer than usual.

**A/B testing and personalization**

* A persona, a customer journey step, or one of their groups can no longer be deleted while a segment uses it. A dialog lists each segment and the item it uses.
* Importing an Umbraco Deploy archive that was exported before Engage 19 now renames the legacy segment names in the document property values.
* Completing an A/B test now warns the editor when the variant content could not be removed from the page.
* Fixed the A/B test scoring table showing percentages 100 times too low.
* Fixed the **Select winning variant** dialog showing 0 visitors for every variant.
* Fixed the A/B test archive, end, and unschedule endpoints accepting a request with missing query parameters. They now return a `400` response.
* Fixed personas, customer journeys, and IP filters failing until a restart after a single failed cache load.
* Fixed the content scoring export returning a `500` response on a site with no content.

**Analytics and reporting**

* The **Visitors** screens in Analytics now read from reporting data. They no longer update live, and some numbers can be lower than before. See [The Visitors screens read reporting data](upgrading/version-specific-upgrade-notes.md#the-visitors-screens-read-reporting-data).
* Realtime mode is removed from the analytics query. A query that asks for realtime data now returns a `400` response.
* The state and county levels are removed from the location drill-down. No view filled them.
* Tracking a pageview no longer scans the device table to find the visitor's device.
* Fixed the cleanup of unused page variants scanning the whole pageview table.

**Developers**

* Engage now registers its services through one composer per package instead of attribute scanning. See [Service registration](upgrading/version-specific-upgrade-notes.md#service-registration).

#### [19.0.0-rc2](https://www.nuget.org/packages/Umbraco.Engage/19.0.0-rc2) (November 25th 2026)

This release candidate adds breaking changes that were not in 19.0.0-rc1. See [version-specific-upgrade-notes.md](upgrading/version-specific-upgrade-notes.md "mention") before you upgrade.

**A/B testing and personalization**

* Pages whose segmented properties exist only inside blocks can now be personalized and A/B tested. Block List, Block Grid, Rich Text, and Single Block properties are supported at any depth.
* Legacy segment names are removed. A migration renames `umarketingsuite_ab-testing_<id>` and `umarketingsuite_personalization_<id>` segments to `engage_ab-testing_<id>` and `engage_personalization_<id>`. The `UseLegacySegmentNames` setting is removed.
* An A/B test variant without a name now blocks the save. The **Edit**, **CSS/JS**, and **Preview** buttons are disabled until the variant has a name.
* Completing an A/B test now refreshes the advice block, the test list, and the document.
* Fixed personalization scores expiring at the wrong time for groups that expire by session. Groups set to never expire no longer drop their scores. A migration corrects the session number of existing scores.
* Fixed personalized pages failing until a restart after a single failed cache load.
* Fixed the Engage document tabs not opening after split view is closed.
* Fixed the Cockpit being injected twice when the Cockpit partial is already in the layout.

**Analytics and reporting**

* The **Segment insights** view in the Personalization insights now reads from reporting data. Deleted segments are no longer listed.
* A reporting analytics query that the data cannot answer now returns a `400` response instead of a `500` response.
* `RequireAnalyticsPermissionForMemberTracking` now defaults to `true`.
* Engage now inserts injected content, such as the analytics script and the Cockpit, directly into the response. Only `text/html` responses are modified.
* Fixed the analytics script failing to start on pages with a form whose first input is wrapped in another element.
* Fixed memory growing with every visitor. A/B test assignments that can never be stored are now dropped, and idle visitors are removed from the in-memory caches.
* Fixed pageview pings for unknown pageviews staying in memory.
* Fixed the goal value rendering on the Engage section dashboard. The dashboard period now defaults to the last 30 days.

**Permissions and licensing**

* The Cockpit no longer receives data for features that the license does not include. A/B test variant details also require the `Engage.AbTesting.Read` verb.
* The reporting status on the Engage section dashboard and the data generation logs are now available with the `Engage.Reporting.Read` verb.
* Added `ILicensedFeatureService.IsFeatureLicensed`, so other packages can check whether a license feature is available.

#### [19.0.0-rc1](https://www.nuget.org/packages/Umbraco.Engage/19.0.0-rc1) (November 17th 2026)

Umbraco Engage 19 adds support for Umbraco CMS 19 and .NET 11.

See [version-specific-upgrade-notes.md](upgrading/version-specific-upgrade-notes.md "mention") for breaking changes.

**Backoffice UI**

* The Engage section now uses a sidebar menu instead of tabs, with three groups: **Insights**, **Optimization**, and **Configuration**. Each area opens as a workspace from the sidebar.
* **Goals**, **Block traffic**, and **Suspicious Activity** are now top-level items in the **Configuration** group.
* Persona and Customer Journey groups are now collections with a table view and a routed workspace (General, Advanced, and Info).
* The **Open cockpit** button is now at the top of the Engage sidebar.
* The Start page is now the Engage section dashboard. It shows an overview with a period picker, a status block with license, reporting data and regeneration information, and a get-started checklist.
* The Analytics section, the Reporting charts and goal table, and the Profiles growth chart now use the Umbraco Analytics UI components.
* The Engage Cockpit has been rewritten with Lit and no longer uses Vue.

**A/B testing and personalization**

* Engage segments are now added to the document workspace by an Engage front-end segment provider. The CMS `GET /segment` endpoint no longer returns Engage segments.
* Previewing a personalization or an A/B test variant now shows the variant without a visitor cookie. Previously, the editor saw the default content unless the browser already had the Engage visitor cookie. Preview no longer creates a visitor cookie or profile.
* Fixed the **Save** and **Submit** buttons not being enabled in the "Create personalized variant" dialog.
* Added the `cockpitSegmentRuleProvider` extension type, so third-party packages can register their own segment rules. The Cockpit reads the registered segment rule manifests instead of a fixed list.

**Analytics and reporting**

* Nightly reporting data generation is now spread across a time window. `DataGenerationTime` now defaults to empty. When it is empty, the processing server picks a random time between 01:00 and 05:00 in the reporting time zone. The server keeps that time across restarts.
* An explicit `DataGenerationTime` is now scheduled in the reporting time zone instead of the server time zone. The Reporting settings panel shows the resolved time, marked "(automatic)" when it was chosen automatically.
* After a restart, a missed automatic run for the current night runs once if it is still before 06:00 in the reporting time zone.
* Average columns in Analytics tables no longer show a total.
* Video playtime averages are now weighted by the number of plays.

**Permissions**

* Access to the Engage backoffice API is now granted through Umbraco user group permission verbs, such as `Engage.Analytics.Read` and `Engage.AbTesting.Write`. A migration moves existing per-group settings to the new verbs.
* The Engage Cockpit now follows the user's access to the Engage section and the Read verbs of their user groups.
