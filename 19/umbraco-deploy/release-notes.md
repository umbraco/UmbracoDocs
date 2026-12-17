---
description: >-
  Get an overview of the things changed and fixed in each version of Umbraco
  Deploy.
---

# Release notes

This section summarizes the changes to Umbraco Deploy and [Deploy Contrib](https://github.com/umbraco/Umbraco.Deploy.Contrib) released in each version. Each version is presented with a link to the [Deploy issue tracker](https://github.com/umbraco/Umbraco.Deploy.Issues/issues) showing a list of issues resolved in the release. The individual issues are also linked from the details.

If there are any breaking changes or other issues to be aware of when upgrading, they are also noted here.

{% hint style="info" %}
If you are upgrading to a new major version, you can find the details about the breaking changes in the [Breaking Changes Overview](upgrading/version-specific.md) article.
{% endhint %}

## Release history

This section contains the release notes for Umbraco Deploy 19, including all changes for this version.

### [19.0.0](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F19.0.0) (December 10th 2026)

* Compatibility with Umbraco CMS 19.0.0.
  * See full details of breaking changes under [Breaking Changes Overview](upgrading/version-specific.md).
* All items from 19.0.0-rc1, 19.0.0-rc2, and 19.0.0-rc3.

### [19.0.0-rc3](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F19.0.0) (December 9th 2026)

* Compatibility with Umbraco CMS 19.0.0-rc5.
  * See full details of breaking changes under [Breaking Changes Overview](upgrading/version-specific.md).
* Fix transfers and restores that run at the same time failing with a duplicate key error on `PK_deploySignature`. Deploy now locks its signature table while writing to it. Upgrading adds this lock to the database.
* Include the start node and the dynamic root of a Multi Node Tree Picker as dependencies of its Data Type. The Data Type is no longer deployed without the content, media, or Document Types it refers to.
* Fix restoring a Document Blueprint that was moved to another folder. Previously, the restore failed with `Parent does not exist or is trashed`.
* Detect trashing an Element folder as a change.
* Detect moving a Member Type into or out of a folder as a change, and update its `.uda` file.
* Require Microsoft.AspNetCore.SignalR.Common 11.0.1 or later, the .NET 11 security release.

### [19.0.0-rc2](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F19.0.0) (December 8th 2026)

* Compatibility with Umbraco CMS 19.0.0-rc3.
  * See full details of breaking changes under [Breaking Changes Overview](upgrading/version-specific.md).
* Add version 2 of the API that environments use to transfer and restore, for load-balanced environments without sticky sessions (session affinity). Version 2 keeps no session on a single server, so the requests of an operation can reach different servers.
  * Set the [`EnvironmentApiVersion`](getting-started/deploy-settings.md#environment-api-version) setting to `V2` on a load-balanced environment to use it. The default is `V1`.
  * Umbraco Cloud environments with load balancing enabled use `V2` by default.
  * Version 2 stores the files of a running operation in the `umbraco/Data/TEMP/DeployOperations` folder. Set the [`OperationFileStore`](getting-started/deploy-settings.md#operation-file-store) setting to `Database` when the servers share the database, but not this folder. The media folder must still be shared between the servers or stored in blob storage.
  * The `SourceDeployBatchSize` and `PackageBatchSize` settings are removed. Transfers and restores are no longer split into batches.
* Record every transfer, restore, partial restore, export, and import in a history, with the items and dependencies it included. Open the **History** tab of the **Deploy overview** panel and use the toggles to show the content and schema dependencies.
* Keep export archives as temporary files of Umbraco CMS, so the download also works when it reaches another server. The CMS removes them after the `TemporaryFileLifeTime`, which is a day by default.
* Fix **Queue for transfer** failing with `Unknown error` for users without access to all languages [#358](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/358). Users with access to some languages can now queue invariant documents, media, and schema items. For documents that vary by culture, the dialog only lists the languages of the document and disables the ones the user can't access.
* Explain why a Deploy operation is denied, such as missing permissions or missing language access, instead of showing `Unknown error`.
* Use the Umbraco CMS terms in the **Deploy overview** panel and in the queue, restore, and export dialogs. Examples are **Include descendants**, **Publish at**, and **Language**. These labels now follow the backoffice language. A queued item now also shows its publish date.
* Show the number of queued items above the transfer queue. Previously, it showed the number of entity types.
* Import languages with a culture that Umbraco CMS accepts but the server doesn't list, such as `en-FR` [#360](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/360). The `IProvideInstalledLanguages` interface is removed.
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
* Rename the release date to publish time, following Umbraco 19. This changes C# members and the `releaseDate` property of the Deploy Management API. See [Publish and unpublish time](upgrading/version-specific.md#publish-and-unpublish-time) for the details.
* Deny creating, updating, and deleting schema in the backoffice in `ReadOnly` [disk mode](getting-started/deploy-settings.md#disk-mode). Previously, these changes were saved and then overwritten by the next schema deployment.
* Remove the clean-up of export archives from the **Status** workspace, including the `deploy-deleteexportarchives` trigger file. See [Delete leftover export archives](upgrading/version-specific.md#delete-leftover-export-archives) when you upgrade from Deploy 17.4, 18.2, or earlier.
* Convert legacy media picker values when the Data Type is migrated to the single media picker of Umbraco 19. This also covers media values in the settings of legacy grid content.
* Keep the layout and the reference to a Library element when migrating a Block List value to a Single Block.
* Add dependencies for the dynamic root of document picker Data Types.
* Check the Document Blueprint start nodes of the user on Deploy operations.
* Move a Library folder when its parent changed, instead of failing the restore.
* Fix transfers and restores failing with a write lock timeout on SQLite.
* Keep the Deploy requests in step with the backoffice session. Previously, the **Status** workspace showed the session timeout warning and the login dialog while the session was still active.
* Add the `TryGetOwnerUserId()` extension method on `IDeployContext`, which returns the user who owns the operation without falling back to the super user.
* Export constants for the Deploy entity action aliases, the entity action registrar, and the entity type mapping from `@umbraco-deploy/backoffice`. The `Deploy.EntityAction.Import` alias is removed from the `DeployEntityActionType` type, because import is no longer an entity action.

### [19.0.0-rc1](https://github.com/umbraco/Umbraco.Deploy.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F19.0.0) (November 12th 2026)

* Compatibility with Umbraco CMS 19.0.0-rc1 and .NET 11.
  * See full details of breaking changes under [Breaking Changes Overview](upgrading/version-specific.md).
* Only transfer to and restore from environments that run Deploy 19. Upgrade all environments of a project before you transfer or restore again.
* Migrate Data Type and user group artifacts from Deploy 18 and earlier to the Umbraco 19 format when importing them. This covers the Data Type changes in Umbraco 19, such as the single and multiple property editors and the minimum and maximum ranges. User groups get the same Library, Document Blueprint, and shared content access as the Umbraco 19 upgrade grants.
* Include the shared (invariant) property values in a transfer limited to some cultures only when you have the **Allow editing shared content** permission. Previously, access to the default language decided this.
* Add the elements that blocks reuse from the Library as dependencies, so they're transferred along with the content that uses them.
* Group the Deploy actions in the actions menu, above **Notifications**. **Transfer now** has its own group in the menu next to **Save and publish**.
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
* Apply changes to the settings that decide which entity types Deploy handles, such as `TransferDictionaryAsContent`, without restarting the site.
* Only connect to environments on a configured workspace URL, and use the configured URL instead of the URL another environment sends.
* Reject a `BaselineApiSecret` shorter than 64 bytes instead of falling back to the project secret.
* Remove the APIs and settings that were marked as obsolete for removal in Deploy 19, including the `Upstream` project setting and the `RemoteTreeDetail` parameter.

## Umbraco.Deploy.Contrib

### [19.0.0](https://github.com/umbraco/Umbraco.Deploy.Contrib/releases/tag/release-19.0.0) (December 10th 2026)

* Compatibility with Umbraco CMS 19.0.0 and Deploy 19.0.0.
* All items from 19.0.0-rc1, 19.0.0-rc2, and 19.0.0-rc3.

### [19.0.0-rc3](https://github.com/umbraco/Umbraco.Deploy.Contrib/releases/tag/release-19.0.0-rc3) (December 9th 2026)

* Compatibility with Umbraco CMS 19.0.0-rc5 and Deploy 19.0.0-rc3.

### [19.0.0-rc2](https://github.com/umbraco/Umbraco.Deploy.Contrib/releases/tag/release-19.0.0-rc2) (December 9th 2026)

* Compatibility with Umbraco CMS 19.0.0-rc3 and Deploy 19.0.0-rc2.

### [19.0.0-rc1](https://github.com/umbraco/Umbraco.Deploy.Contrib/releases/tag/release-19.0.0-rc1) (November 13th 2026)

* Compatibility with Umbraco CMS 19.0.0-rc1, Deploy 19.0.0-rc1, and .NET 11.
* Convert legacy dropdown property values when the Data Type is migrated to the `Umbraco.DropDown.Single` editor. Previously, these values were imported without conversion.
  * `AddLegacyMigrators()` registers the five new `*ToSingleDropDownPropertyTypeMigrator` classes. If you register the legacy property type migrators one by one, add the new ones as well. For more information, see the [Migrating from Umbraco 7](deployment-workflow/import-export/import-export-v7.md) article.