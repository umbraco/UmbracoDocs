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

#### [19.0.1](https://www.nuget.org/packages/Umbraco.Engage/19.0.1) (December 18th 2026)

**Upgrading**

* Fixed the upgrade step that corrects the session number on personalization scores timing out on sites with large amounts of analytics data. This affected upgrades from a version older than Engage 17.6.1 or 18.3.1. Engage disabled itself after the timeout, and the backoffice showed "Umbraco Engage is unavailable" on every start until the step was run by hand. The step is much faster on large databases and no longer has a command timeout. Sites stuck at this step complete the upgrade on their next start with 19.0.1.

**Backoffice**

* Fixed page view goals with a regular expression trigger opening with the page picker and no pages after being transferred with Umbraco Deploy. They now open as regular expression goals with their pattern.

#### [19.0.0](https://www.nuget.org/packages/Umbraco.Engage/19.0.0) (December 10th 2026)

See [version-specific-upgrade-notes.md](upgrading/version-specific-upgrade-notes.md "mention") for breaking changes.

{% hint style="warning" %}
**Upgrading from 19.0.0-rc2:** a database that has run 19.0.0-rc2 needs a manual step before the site starts on 19.0.0. Without it, Engage is disabled after the upgrade. See [Upgrading from 19.0.0-rc2](upgrading/version-specific-upgrade-notes.md#upgrading-from-19.0.0-rc2). Sites that upgrade from Engage 17, Engage 18, or 19.0.0-rc1 are not affected.
{% endhint %}

Engage 19.0.0 also includes the changes in Engage 17.6.1 and Engage 18.3.1, which are released on the same day. Those changes are listed in the release notes for Engage 17 and Engage 18, and are not repeated here.

The changes below were made after 19.0.0-rc2.

**Upgrading**

* Engage 19 now upgrades only from Engage 17 or Engage 18. A database on an older Engage version is refused at startup and is left unchanged. See [Engage 19 upgrades only from Engage 17 or 18](upgrading/version-specific-upgrade-notes.md#engage-19-upgrades-only-from-engage-17-or-18).

**A/B testing and personalization**

* Importing an Umbraco Deploy archive that was exported before Engage 19 now renames the legacy segment names in the document property values.
* Fixed the **Select winning variant** dialog showing 0 visitors for every variant.
* Fixed the content scoring export returning a `500` response on a site with no content.
* Fixed the persona and customer journey locks in the Cockpit responding to a click although the change was never saved. The locks are now read-only.

**Analytics and reporting**

* The **Visitors** screens in Analytics now read from reporting data. They no longer update live, and some numbers can be lower than before. See [The Visitors screens read reporting data](upgrading/version-specific-upgrade-notes.md#the-visitors-screens-read-reporting-data).
* Realtime mode is removed from the analytics query. A query that asks for realtime data now returns a `400` response.
* The state and county levels are removed from the location drill-down. No view filled them.
* Fixed the **Last month** date range ending on the wrong day. In a 31-day month it ended on the 1st of the current month, and in a 30-day month it ended a day early. Its comparison period, and the comparison period for **This month**, could also end in the wrong month.
* Fixed **Previous year** and the **This year** comparison moving 29 February to 1 March.
* Fixed the previous period starting and ending a day early when the date range includes the day the clocks go back in autumn.
* Fixed profiles with no engaged time being left out of the profile list when **Include high potential profiles** is turned off.

**Backoffice**

* Editors without access to the **Settings** section no longer see the **Edit Document Type** button on the **Personalization** tab and the A/B testing screens. Where it was the only action, a message asks them to contact an administrator ([Issue #129](https://github.com/umbraco/Umbraco.Engage.Issues/issues/129)).

**Developers**

* Engage now registers its services through one composer per package instead of attribute scanning. See [Service registration](upgrading/version-specific-upgrade-notes.md#service-registration).

#### [19.0.0-rc2](https://www.nuget.org/packages/Umbraco.Engage/19.0.0-rc2) (November 25th 2026)

This release candidate adds breaking changes that were not in 19.0.0-rc1. See [version-specific-upgrade-notes.md](upgrading/version-specific-upgrade-notes.md "mention") before you upgrade.

**A/B testing and personalization**

* Pages whose segmented properties exist only inside blocks can now be personalized and A/B tested. See the [Personalizing Blocks](marketers-and-editors/personalization/personalizing-blocks.md) article for the setup and the limitations.
* Legacy segment names are removed. A migration renames `umarketingsuite_ab-testing_<id>` and `umarketingsuite_personalization_<id>` segments to `engage_ab-testing_<id>` and `engage_personalization_<id>`. The `UseLegacySegmentNames` setting is removed.

**Analytics and reporting**

* `RequireAnalyticsPermissionForMemberTracking` now defaults to `true`.
* Fixed the goal value rendering on the Engage section dashboard. The dashboard period now defaults to the last 30 days.

**Permissions and licensing**

* The reporting status on the Engage section dashboard and the data generation logs are now available with the `Engage.Reporting.Read` verb.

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
* Fixed the **Save** and **Submit** buttons not being enabled in the "Create personalized variant" dialog.
* Added the `cockpitSegmentRuleProvider` extension type, so third-party packages can register their own segment rules. The Cockpit reads the registered segment rule manifests instead of a fixed list.
