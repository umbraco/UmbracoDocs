---
description: >-
  A guide displaying the options available in the Settings section in Umbraco
  CMS backoffice.
---

# Settings Dashboards

The **Settings** section of the Umbraco backoffice has its own set of default dashboards. In this article, you can get an overview of each dashboard available in the **Settings** section:

<details>

<summary>Welcome</summary>

The Welcome dashboard is the first dashboard in the Settings section. Like all dashboards, it has a customizable view and links to different resources for developing your Umbraco website.

For more information about creating custom dashboards, see the [Dashboards](../../../extend-your-project/backoffice-extensions/extending-overview/extension-types/dashboard.md) article.

</details>

<details>

<summary>Examine Management</summary>

The Examine Management dashboard provides an overview of the Examine functionality available directly within the Umbraco backoffice. The Umbraco backoffice allows you to view details about your Examine indexes and searchers - all in one place. You can see which fields are being indexed and rebuild the indexes if there's a problem. You can also test keywords to see what results will be returned.

For more information about Examine Management, see the [Examine Management](../../../develop-with-umbraco/application-code/examine/examine-management.md) article.

</details>

<details>

<summary>Published Status</summary>

The Published Status dashboard displays the status of your site in the Published Cache Status section alongside the Content and Media nodes value. The Caches section provides three options: Memory Cache, Database Cache, and Internals.

* Memory Cache - Reloads the in-memory cache by entirely reloading it from the database cache. Use it when you think that the memory cache has not been properly refreshed.
* Database Cache - Rebuilds the database cache that is the content of the `cmsContentNu` table. Use it when reloading the Memory Cache is not enough and you think that the database cache has not been properly generated.
* Internals - Lets you trigger a NuCache snapshots collection.

{% hint style="info" %}
As of Umbraco 15 `IPublishedSnapshot`, `IPublishedSnapshotAccessor`, and `SnapshotCache` are all obsolete.
{% endhint %}

</details>

<details>

<summary>Models Builder</summary>

Models builder is a tool that can generate a complete set of strongly-typed published content models for Umbraco. Models are available in both controllers and views. When using the Models Builder, the content cache does not return `IPublishedContent` objects anymore but returns strongly typed models implementing `IPublishedContent`.

The Models Builder dashboard displays the following information:

* Details on how Models Builder is configured, that is: `InMemoryAuto`, `Nothing`, `SourceCodeAuto`, and `SourceCodeManual`.
* Provides a button to generate models (if the models mode is `SourceCodeManual` mode only).
* Reports the last error (if any) that would have prevented models from being properly generated.

For more information about Models Builder, see the [Models Builder](../../../develop-with-umbraco/templating-and-rendering/templating/modelsbuilder/) article.

</details>

<details>

<summary>Health Check</summary>

Health Checks are used to determine the status of your Umbraco project. It is a handy list of checks to see if your Umbraco installation is configured according to best practices. It's possible to add your custom-built health checks.

For more information about Health Checks, see the [Health Check](../../../run-in-production/infrastructure-and-ops/health-check/) articles.

</details>

<details>

<summary>Profiling</summary>

You can use the built-in performance profiler to assess the performance when rendering pages. To activate the profiler for a specific page rendering, add `umbDebug=true` to the querystring when requesting the page.

The Profiling dashboard provides a toggle option - `Activate the profiler by default` to keep the profiler active by default for all page renderings. You can use this option without having to set `umbDebug=true` on each page request. The toggle button sets a cookie named `UMB-DEBUG` in your browser, which then activates the profiler automatically.

For more information about MiniProfiler, see the [MiniProfiler](../../../develop-with-umbraco/testing-and-debugging/miniprofiler.md) article.

</details>

<details>

<summary>Telemetry Data</summary>

The Telemetry Data dashboard is a consent screen that is used for collecting system and usage information from your installation. Here, you can see what type of data is being collected and even adjust the level of reporting. Currently, there are three levels available: **Minimal**, **Basic**, and **Detailed**.

**Detailed** is the default option where the data sent contains:

* Anonymized site ID and environment ID, Umbraco version, and packages installed.
* Number of: Root nodes, Content nodes, Media, Document Types, Templates, Languages, Domains, User Groups, Users, Members, backoffice external login providers, and Property Editors in use.
* System information: Webserver, server OS, server framework, server OS language, and database provider.
* Configuration settings: Models Builder mode, if a custom Umbraco path exists, ASP.NET Core environment, whether the Delivery API is enabled and allows public access, and if you are in debug mode.

**Basic** contains:

* Anonymized site ID and environment ID, Umbraco version, and packages installed.

**Minimal** contains:

* Anonymized site ID and environment ID only.

You can see the specific data being sent on each of the levels directly in the **Telemetry Data** Dashboard.

**Site ID and environment ID**

{% hint style="info" %}
The environment ID is sent from Umbraco 17.10. In earlier versions, only the site ID is sent.
{% endhint %}

The site ID identifies your project. It comes from the [`Umbraco:CMS:Global:Id`](../../../develop-with-umbraco/configuration/globalsettings.md#id) setting, which is set once and stored with the project. All environments of a project, such as local, staging, and live, share the same site ID.

The environment ID identifies a single environment. It is a random GUID stored in the database, in the `umbracoKeyValue` table under the `UmbracoEnvironmentId` key. The ID is created when you install Umbraco, or when you upgrade an existing site. It isn't derived from the machine, host name, domain, or database, and holds no personal data.

Because the environment ID is stored in the database, all servers in a load-balanced environment share it. A copy of another environment's database reports that environment's ID. For example, a live database restored to a local machine reports the live environment ID. To give the copy its own ID, delete the `UmbracoEnvironmentId` row. A new ID is created the next time telemetry is sent from a server with the `Single` or `SchedulingPublisher` role.

Telemetry is sent once a day. Only servers with the `Single`, `SchedulingPublisher`, or `Unknown` role send the report. A load-balanced environment with one scheduling publisher therefore sends one report, rather than one per server. For more information about server roles, see the [Umbraco in Load Balanced Environments](../../../run-in-production/infrastructure-and-ops/server-setup/load-balancing/README.md) article.

Additionally, Telemetry Data also sends anonymized, analytical data on package usage in Umbraco. Having solid data on package usage is important for both package developers and the Umbraco ecosystem.

For more information about Package Telemetry, see the [Package Telemetry](https://umbraco.com/blog/umbraco-92-release/) section in the Umbraco 9.2 Release Blog Post.

</details>
