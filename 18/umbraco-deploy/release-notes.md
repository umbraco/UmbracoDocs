---
description: >-
  Get an overview of the things changed and fixed in each version of Umbraco
  Deploy.
---

# Release notes

This section summarizes the changes to Umbraco Deploy and [Deploy Contrib](https://github.com/umbraco/Umbraco.Deploy.Contrib) released in each version. Each version is presented with a link to the [Deploy issue tracker](https://github.com/umbraco/Umbraco.Deploy.Issues/issues) showing a list of issues resolved in the release. The individual issues are also linked from the details.

If there are any breaking changes or other issues to be aware of when upgrading, they are also noted here.

{% hint style="info" %}
If you are upgrading to a new major version, you can find the details about the breaking changes in the [version-specific updates](upgrading/version-specific.md) article.
{% endhint %}

## Release history

This section contains the release notes for Umbraco Deploy 18, including all changes for this version.

### [18.3.0](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.3.0) (December 10th 2026)

* All items from 18.3.0-rc1, 18.3.0-rc2, and 18.3.0-rc3.

### [18.3.0-rc3](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.3.0) (December 9th 2026)

* Fix transfers and restores that run at the same time failing with a duplicate key error on `PK_deploySignature`. Deploy now locks its signature table while writing to it. Upgrading adds this lock to the database.
* Show the login dialog when the backoffice session ends during Deploy requests, instead of repeated `Unknown error` notifications. After signing in again, Deploy retries the request and reconnects the progress updates of running operations.
* Include the start node and the dynamic root of a Multi Node Tree Picker as dependencies of its Data Type. The Data Type is no longer deployed without the content, media, or Document Types it refers to.
* Fix restoring a Document Blueprint that was moved to another folder. Previously, the restore failed with `Parent does not exist or is trashed`.
* Detect moving or trashing an Element folder as a change, and move the folder on restore when its parent changed. Previously, the restore failed with `Moving containers is not supported`.
* Detect moving a Member Type into or out of a folder as a change, and update its `.uda` file.
* Add `TryGetOwnerUserId` to the Deploy context, and export the aliases of the Deploy entity actions as constants from the backoffice package, as in Deploy 19.
* Require Microsoft.AspNetCore.SignalR.Common and Microsoft.Extensions.Logging.Abstractions 10.0.16 or later, the .NET 10 security release.

### [18.3.0-rc2](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.3.0) (December 8th 2026)

* Add version 2 of the API that environments use to transfer and restore, for load-balanced environments without sticky sessions (session affinity). Version 2 keeps no session on a single server, so the requests of an operation can reach different servers.
  * Set the [`EnvironmentApiVersion`](getting-started/deploy-settings.md#environment-api-version) setting to `V2` on a load-balanced environment to use it. The default is `V1`.
  * An environment set to `V2` only accepts transfers and restores from environments that run Deploy 18.3 or later. These environments switch to version 2 by themselves, without a change to their settings.
  * Umbraco Cloud environments with load balancing enabled use `V2` by default.
  * Version 2 stores the files of a running operation in the `umbraco/Data/TEMP/DeployOperations` folder. Set the [`OperationFileStore`](getting-started/deploy-settings.md#operation-file-store) setting to `Database` when the servers share the database, but not this folder. The media folder must still be shared between the servers or stored in blob storage.
  * Version 2 ignores the [`SourceDeployBatchSize` and `PackageBatchSize`](getting-started/deploy-settings.md#batch-settings) settings. Both settings are obsolete and will be removed in Deploy 19.
* Record every transfer, restore, partial restore, export, and import in a history, with the items and dependencies it included. Open the **History** tab of the **Deploy overview** panel and use the toggles to show the content and schema dependencies.
* Keep export archives as temporary files of Umbraco CMS, so the download also works when it reaches another server. The CMS removes them after the `TemporaryFileLifeTime`, which is a day by default.
* Fix **Queue for transfer** failing with `Unknown error` for users without access to all languages [#358](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/358). Users with access to some languages can now queue invariant documents, media, and schema items. For documents that vary by culture, the dialog only lists the languages of the document and disables the ones the user can't access.
* Explain why a Deploy operation is denied, such as missing permissions or missing language access, instead of showing `Unknown error`.
* Use the Umbraco CMS terms in the **Deploy overview** panel and in the queue, restore, and export dialogs. Examples are **Include descendants**, **Publish at**, and **Language**. These labels now follow the backoffice language. A queued item now also shows its publish date.
* Show the number of queued items above the transfer queue. Previously, it showed the number of entity types.
* Import languages with a culture that Umbraco CMS accepts but the server doesn't list, such as `en-FR` [#360](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/360). The `IProvideInstalledLanguages` interface is obsolete and no longer used.
* Stop updating the Deploy signature of a member on every login [#361](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/361). This lowers the database load on sites with many member logins.
* Fix Document Types without a history cleanup policy showing as changed in the schema comparison when their `.uda` file has no `HistoryCleanup` property. The checksum of every Document Type without a cleanup policy changes once. Environments on different versions show these Document Types as changed until all of them are upgraded.
* Deploy the schema when a `deploy` trigger file arrives while another operation runs. Previously, the trigger file was skipped and stayed in place. Deploy now retries until the [`DiskOperationsTimeout`](getting-started/deploy-settings.md#timeout-settings) passes.
* Run schema deployments on Umbraco Cloud while the license is still being validated. Previously, the first schema deployment of a new environment could fail with `license check failed with status: Pending`.
* Release media files after calculating their checksum. Previously, a file could stay locked for minutes after a restore or export, and a following import or transfer failed with `being used by another process`.
* Return a validation error instead of a server error when importing schema in `ReadOnly` [disk mode](getting-started/deploy-settings.md#disk-mode).
* Convert a media path in the settings of legacy grid content when migrating it. Previously, the value was lost.
* Read the transfer queue once per request when marking the queued items in trees and collections.
* Log expected failures, such as a busy environment, as warnings instead of errors.
* Show the import options in an **Options** box.
* Show a loader while the **Schema** and **Status** workspaces of Deploy in the **Settings** section load.

### [18.3.0-rc1](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.3.0) (November 12th 2026)

* Add three health checks in a new **Deploy** group on the **Health Check** dashboard in the **Settings** section. Each check offers actions to fix what it reports:
  * **UDA file versions** reports `.uda` files written by another version of Deploy, and files that can't be read. Files from a newer version are errors, files from an older major version are warnings. Use **Migrate** to update outdated files to the installed version. In `ReadOnly` [disk mode](getting-started/deploy-settings.md#disk-mode), Migrate isn't offered: migrate on a development environment and update the files in your build.
  * **Schema comparison** reports schema items without a `.uda` file, `.uda` files without a schema item, and items that differ from their file. Use **Export schema** or **Deploy schema** to bring them in line.
  * **Failed disk operation** reports when the last disk operation failed, such as a schema deployment. Use **Dismiss** to clear the failure. The details stay in the logs.
* Add a **Version** column to the schema comparison, showing whether each `.uda` file was written by the installed version of Deploy.
* Show a **View progress** button on the Deploy dashboard while an operation runs.
* Keep the export queue empty after **Export to Zip** or **Clear queue**. Previously, the exported items returned after reloading the page.
* Offer **Include subitems** when exporting a dictionary item with children, with `TransferDictionaryAsContent` enabled. Items without subitems to export are added to the export queue directly, without opening the dialog.
* Only offer to include the items below in the **Partial Restore** dialog for entity types that support it. Members no longer show this option.
* Show the tree name, such as **Members** or **Dictionary**, in the header of the remote item picker instead of the entity type alias.

### [18.2.0](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.2.0) (November 5th 2026)

* All items from 18.2.0-rc1 and 18.2.0-rc2.

### [18.2.0-rc2](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.2.0) (October 30th 2026)

* Show the **Queue for Transfer** and restore actions on Umbraco Forms and Umbraco Commerce entities [#355](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/355). Entity types that packages register for these actions are now added when the action loads after the package.
* Delete the `.uda` files and signatures of the descendants when deleting a dictionary item [#356](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/356). Previously, the next schema deployment failed with `ParentNotFound`. If you already committed the `.uda` files of these descendants, remove them manually.
* Include the log in the schema deployment status report again. Deploy no longer writes the `deploy.log` file, which stayed empty.
* Report a schema deployment that fails without an error message as failed instead of completed. A failure recorded right after a completed deployment now stays visible.
* Show the Deploy dashboard status as ready instead of an error when the Deploy folder doesn't exist yet.
* Remove the double slash from remote tree and content comparison requests when a workspace URL ends with a slash.

### [18.2.0-rc1](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.2.0) (October 13th 2026)

* Pick any item from the remote environment in the **Partial Restore** dialog, including members. Items that don't exist on the local environment are included too ([discussion #321](https://github.com/umbraco/Umbraco.Deploy.Issues/discussions/321)). The picker pages through the remote tree and you can search it by name. Members also match on username and email. Elements and element folders can be picked, and element folders can be restored with their descendants. A remote environment running an older Deploy version returns the items as before.
  * Service connectors in packages can provide this tree by implementing the new [`ITreeServiceConnector`](extending/extending.md#partial-restore-of-remote-items) interface. The `RemoteTreeDetail` parameter used to register a remote tree is obsolete and will be removed in Deploy 19.
* Offer to include descendants when you queue or export an item from a collection [#353](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/353). Previously, the **Include subitems** option was missing and the descendants were left out.
* Create redirects for moved and renamed documents on the receiving environment when transferring or restoring them [#354](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/354). Redirects had not been created on the receiving environment since Deploy 15.
* Restore a trashed document or media item without its trashed descendants when running Umbraco CMS 18.2.0 or later. The descendants stay in the recycle bin until they are transferred or restored themselves [#267](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/267). Earlier CMS versions still restore the whole trashed subtree ([umbraco/Umbraco-CMS#23417](https://github.com/umbraco/Umbraco-CMS/issues/23417)).
* Add the [`DiskMode`](getting-started/deploy-settings.md#disk-mode) setting with the values `ReadWrite` (default) and `ReadOnly`. Use `ReadOnly` when the deployed build is the only source of schema, for example in CI/CD pipelines or containers. Deploy then doesn't write to its folder on disk.
* Add the [`StartupOperations`](getting-started/deploy-settings.md#startup-operations) setting to run schema operations in the background after startup, without a trigger file. The flags are `None` (default), `DeploySchema`, and `CleanSchema`.
* Use the environment alias as the type of an Umbraco Cloud environment: `dev`, `stage`, `live`, or the alias of a flexible environment. Previously, the types were `development`, `staging`, and `live`. Update any code that checks `ICurrentEnvironmentInfo.Type`. The backoffice now labels environments by their name.
* Queue a schema deployment requested through `extract/start` after the one already running on the server, instead of skipping it. The changed schema files are now always deployed. On load-balanced environments, the status report returns `Unknown` instead of an error for a deployment running on another server.
* Report a cancelled deployment operation as failed instead of completed, for example when the environment shuts down. A new operation clears the `deploy-failed` status of the previous one when it starts.
* Export the schema on the first boot after an unattended install of Umbraco Deploy Cloud when there are no schema files to import. The schema created by the install, such as the default Data Types, now gets `.uda` files.
* Restore the separate **Schema files** checkbox in the import dialog. Clearing the **Schema** checkbox now excludes schema from the import.
* Fix the 500 error when exporting a single dictionary item with `TransferDictionaryAsContent` enabled.
* Add the [`BaselineUrl`](getting-started/deploy-settings.md#baseline-settings) setting to configure the Baseline project. The setting replaces the Umbraco Cloud-only `Upstream` project setting, which is now obsolete. On-Premises installations offer the Baseline workspace on the first configured workspace.
* Add the [`BaselineApiSecret` and `ChildApiSecrets`](getting-started/deploy-settings.md#baseline-settings) settings. A Child project signs its requests to the Baseline project with its Baseline secret. The Baseline project accepts the secret of each Child project on the endpoints used by a restore. Without a Baseline secret, the Child project uses its project secret and logs a warning.
* Match environment URLs on their scheme, host, port, and path segments. Only ping back and pull files from hosts of a configured workspace. A source environment whose application URL isn't a configured workspace URL pushes its files to the target instead.
* Reject transfers to the Baseline workspace. The Baseline project is only available for restores.

### [18.1.1](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.1.1) (September 24th 2026)

* Skip property values for a culture or segment the property type no longer varies by, fixing `Variation "<culture>,<segment>" is not supported by the property type` during transfers and restores [#8](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/8).
* Encode item and environment names shown in the restore and schema comparison dialogs, and in the progress log.

### [18.1.0](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.1.0) (September 17th 2026)

* All items from 18.1.0-rc1 and 18.1.0-rc2.

### [18.1.0-rc2](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.1.0) (September 11th 2026)

* Keep property types that are not in a property group when deploying changes to document, media, and member types. Previously, deploying a changed type deleted the content stored in those properties. The data loss affected all Deploy versions since 14.0 and became visible with Umbraco CMS 17.2.0 after [umbraco/Umbraco-CMS#21585](https://github.com/umbraco/Umbraco-CMS/pull/21585).
* Interpret the release date in the **Queue for transfer** dialog in the editor's time zone instead of the server's time zone [#350](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/350). The transfer queue dashboard and the compare dialog show schedule dates in the editor's local time. Items queued before the upgrade were stored in the source server's local time and are read as UTC after upgrading. Their release date shifts unless the source server runs in UTC.
* Reject bearer tokens with a timestamp outside the [`SessionTimeout`](getting-started/deploy-settings.md#timeout-settings) setting (20 minutes by default). Environment clocks must be roughly in sync. Every request uses a new token, so long-running operations are not affected.
* Authenticate environment API requests with an ASP.NET Core authentication scheme instead of middleware. Packages that register endpoints early in the request pipeline no longer cause every environment request to fail with a 403 error. Authentication failures now return a 401 status code instead of a 500.
* Keep the relations returned by a remote environment when updating or reviewing a manifest, so restores from a remote environment create relations again.
* Show the schema mismatch details instead of a "Could not retrieve artifact" error when an artifact does not exist in the remote environment.
* Fail a transfer or restore when a file is missing on the source environment. Previously, the target created the item without its file when it pulled the files from the source. The error message lists all missing files.
* Add OpenAPI documents for the Deploy Environment API and Deploy Schema API to the OpenAPI UI at `/umbraco/openapi`, next to the Deploy Management API. The `umbracodeploy/extract` and `umbracodeploy/statusreport` routes are documented in lowercase. The URLs stay case-insensitive.

### [18.1.0-rc1](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.1.0) (September 4th 2026)

* Register dependencies for rich text local links in the `{localLink:<guid>}` format, so linked documents and media are transferred with the content [#348](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/348).
* Start the operations on the Deploy dashboard from the Management API, fixing operations that could remain pending indefinitely and reporting the progress of every operation.
* Add granular user permissions for the **Queue for Transfer**, **Partial Restore**, and **Export** actions on elements and element folders.
* Report the cause of unexplained 403 errors returned by the environment API. Redirects are no longer followed when calling a remote environment, because a redirect strips the authorization header.
* Reduce the memory used while setting cached signatures, using the new `ExpandRangePageSize` and `SetSignaturesBatchSize` settings.
* Apply Deploy configuration changes without restarting the site. Invalid configuration no longer prevents the site from starting.
* Run start-up operations while the license validation result is still unknown, so triggers like `deploy-on-start` are no longer skipped on newly created environments.
* Load the Deploy backoffice code on demand, reducing the amount loaded on every backoffice page.

### [18.0.1](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.0.1) (July 21st 2026)

* Update public access role rules when a member group is renamed during a deploy.
* Map Deploy endpoints when booting during an unattended upgrade (`RuntimeLevel.Upgrading`).
* Transfer invariant properties when deploying the default culture [#249](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/249).
* Fix restore of trashed content leaving a stale recycle bin path and level [#267](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/267).
* Normalize document culture code casing on import to prevent duplicate culture variation rows [#271](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/271) [#280](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/280).
* Improve condition lifecycle management, fixing the Deploy dashboard occasionally loading blank on init and refresh [#346](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/346).

### [18.0.0](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.0.0) (June 25th 2026)

* Compatibility with Umbraco CMS 18.0.0.
* Fix `umbracodeploy` trigger route URLs broken by the Umbraco 18 routing migration. POST endpoints under `/umbraco/umbracodeploy/...` now resolve correctly.
* Register Deploy routes and SignalR hubs during the Upgrading runtime level.
* Fix the partial restore progress display and restore the work completion view.
* Fix the partial restore modal not auto-selecting the only available restore environment.
* Disambiguate queue root items by entity type, so each tree's root can be queued independently.
* Gate the **Open Umbraco Cloud project** action to Cloud projects only, and link directly to the project URL.

### [18.0.0-rc3](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.0.0) (June 19th 2026)

* Compatibility with Umbraco CMS 18.0.0-rc3.
* Throw a clear error when the API key or secret is not configured on the environment.

### [18.0.0-rc2](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.0.0) (June 5th 2026)

* Compatibility with Umbraco CMS 18.0.0-rc2.
* Restrict Deploy SignalR hubs to WebSockets when the `Umbraco:CMS:SignalR:ClientShouldSkipNegotiation` CMS setting is enabled.

### [18.0.0-rc1](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.0.0) (June 5th 2026)

* Compatibility with Umbraco CMS 18.0.0-rc1.
  * See full details of breaking changes under [Version Specific Upgrade Details](upgrading/version-specific.md).
* Add support for transferring, restoring, importing, and exporting elements (publishable, versioned content items in the new Library section).
* Migrate Nested Content (when `MaxItems = 1`) and single-block-mode Block List configurations to the new `Umbraco.SingleBlock` editor at import time.
* Major UI/UX overhaul of the Deploy experience in the backoffice. See [Backoffice UX refresh](release-notes.md#backoffice-ux-refresh) below for details.
* Improved support for running Deploy on load-balanced backoffice instances:
  * Prevent `ARRAffinity` cookie loss on load-balanced targets by disabling `HttpClient` handler rotation, so long-running restores stay routed to the same target instance.
  * Add a cluster-wide Deploy worker lock to prevent concurrent deploys across load-balanced backoffice instances.
  * Process Deploy disk triggers on a single load-balanced server instead of racing on every node.

#### Backoffice UX refresh

Version 18 introduces a redesigned Deploy experience in the backoffice:

* A new sidebar workspace, launched from the environment name header app, replaces the transfer queue dashboard in the Content section. The workspace provides a single overview of the transfer queue, export queue, import, and restore environment operations.
* Redesigned transfer, queue, restore, compare, and export modals with consistent styling, improved error surfacing, and a cleaner status and operation layout.
* Refreshed status, schema, and configuration views in the management dashboard.

## Umbraco.Deploy.Contrib

### [18.0.0](https://github.com/umbraco/Umbraco.Deploy.Contrib/releases/tag/release-18.0.0) (June 25th 2026)

* Compatibility with Umbraco 18.0.0 and Deploy 18.0.0.

### [18.0.0-rc1](https://github.com/umbraco/Umbraco.Deploy.Contrib/releases/tag/release-18.0.0-rc1) (June 24th 2026)

* Compatibility with Umbraco 18.0.0-rc3 and Deploy 18.0.0-rc3.

## Legacy release notes

You can find the release notes for versions out of support in the [Legacy documentation on GitHub](https://github.com/umbraco/UmbracoDocs/blob/umbraco-eol-versions/11/umbraco-deploy/release-notes.md) and [Umbraco Deploy Package page](https://our.umbraco.com/packages/developer-tools/umbraco-deploy/).
