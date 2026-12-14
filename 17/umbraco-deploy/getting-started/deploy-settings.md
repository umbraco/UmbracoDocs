---
description: >-
  Learn about the different settings and configurations available in Umbraco
  Deploy.
---

# Configuration

Most configuration for Umbraco Deploy is provided via the dotnet configuration. This is most often stored in the `appsettings.json` file found at the root of your Umbraco website. If the configuration has been customized to use another source, then the same keys and values discussed in this article can be applied there.

The convention for Umbraco configuration is to have package based options stored as a child structure below the `Umbraco` element, and as a sibling of `CMS`. Umbraco Deploy configuration follows this pattern, i.e.:

```json
{
  ...
  "Umbraco": {
    "CMS": {
        ...
    },
    "Deploy": {
        ...
    }
  }
}
```

There are some required settings but most configuration for Umbraco Deploy is optional. In other words, values have defaults that will be applied if no configuration is available for a particular key.

For illustration purposes, the following structure represents the full set of options for configuration of Umbraco Deploy, along with the default values. This will help when you need to provide a different setting to understand where it should be applied.

```json
{
  ...
  "Umbraco": {
    "Deploy": {
      "Settings": {
        "ApiKey": "<your API key here>",
        "ApiSecret": "<your API secret here>",
        "BaselineUrl": "",
        "BaselineApiSecret": "",
        "ChildApiSecrets": {},
        "Edition": "Default",
        "ExcludedEntityTypes": [],
        "RelationTypes" : [],
        "ValueConnectors": [],
        "SessionTimeout": "0.0:20:00",
        "SourceDeployTimeout": "0.0:20:00",
        "DatabaseCommandTimeout": "0.0:20:00",
        "EnableSignatureCacheReads": true,
        "HttpClientTimeout": "0.0:20:00",
        "DiskOperationsTimeout": "0.0:05:00",
        "SourceDeployBatchSize": null,
        "PackageBatchSize": null,
        "MaxRequestLength": null,
        "AllowIgnoreDependenciesOperations": "None",
        "IgnoreBrokenDependenciesBehavior": "Restore",
        "AcceptInvalidCertificates": false,
        "TransferFormsAsContent": true,
        "AllowFormSecurityDeploymentOperations": "FormsUserConfiguration",
        "TransferDictionaryAsContent": false,
        "IgnoreMissingLanguagesForDictionaryItems": false,
        "SetEmptyDictionaryItemsOnTransfer": true,
        "AllowMembersDeploymentOperations": "None",
        "TransferMemberGroupsAsContent": false,
        "ExportMemberGroups": true,
        "ExportUserGroups": false,
        "ReloadMemoryCacheFollowingDiskReadOperation": false,
        "AllowDomainsDeploymentOperations": "None",
        "AllowWebhooksDeploymentOperations": "None",
        "TrashedContentDeploymentOperations": "Import",
        "PostDeploySchemaOperation": "None",
        "DiskMode": "ReadWrite",
        "StartupOperations": "None",
        "EnvironmentApiVersion": "V1",
        "OperationFileStore": "FileSystem",
        "PreferLocalDbConnectionString": false,
        "MediaFileChecksumCalculationMethod": "PartialFileContents",
        "NumberOfSignaturesToUseAllRelationCache": 100,
        "ContinueOnMediaFilePathTooLongException": false,
        "SuppressCacheRefresherNotifications": false,
        "ResolveUserInTargetEnvironment": false,
        "Suspensions": {
          "DiskRead": "All",
          "PartialRestore": "All",
          "Restore": "All",
          "Deploy": "All",
          "Import": "All",
          "Export": "All"
        },
        "HideConfigurationDetails": false,
        "HideVersionDetails": false,
        "ValidateDependenciesOnImport": true
      },
      "ImportOnStartup": {
        "Enabled": true,
        "Files": ["~/umbraco/Deploy/import-on-startup.zip"],
        "FileAction": "Delete",
        "WarningsAsErrors": false,
        "EntityTypes": [],
        "Cultures": [],
        "Username": null
      }
    }
  }
}
```

Some configuration is applied via code rather than application settings. Where this is the case is also discussed in the sections to follow.

## Configuration via application settings

### ApiKey or ApiSecret

The `ApiKey` is a random string (of at least 10 characters) set to the same value on all environments to authenticate HTTP requests between them. For improved security, set the `ApiSecret` to a cryptographically random value of 64 bytes instead (using Base64-encoding).

### Baseline settings <a href="#baseline-settings" id="baseline-settings"></a>

A Child project can restore content from the environment of its Baseline project. The Child project signs these requests with its own Baseline secret instead of its `ApiSecret`. This allows each Child project to have a unique `ApiSecret`.

Configure the following settings on the Child project:

* `BaselineUrl` - the URL of the Baseline project environment to restore from. Deploy offers the Baseline as a restore source on the first configured workspace and when running locally. An invalid URL, or a URL containing credentials, is skipped with a warning.
* `BaselineApiSecret` - the Baseline secret, set to a cryptographically random value of at least 64 bytes (using Base64-encoding).

```json
"Umbraco": {
  "Deploy": {
    "Settings": {
      "BaselineUrl": "https://baseline.example.com",
      "BaselineApiSecret": "<Base64-encoded Baseline secret>"
    }
  }
}
```

Configure the following setting on the Baseline project environment that Child projects restore from:

* `ChildApiSecrets` - the `BaselineApiSecret` of each Child project, keyed by a name for the connection. To revoke the access of a Child project, remove its entry.

A request signed with a Baseline secret is only accepted by the endpoints used to restore. All other endpoints return a 403 status code, so a Child project can't transfer to its Baseline project.

{% hint style="warning" %}
Never commit `ChildApiSecrets` to the repository of the Baseline project, because Child projects are created from it. Set the secrets as environment variables or user secrets instead, for example `Umbraco__Deploy__Settings__ChildApiSecrets__<name>`.
{% endhint %}

Invalid entries, such as a secret shorter than 64 bytes, are skipped with a warning instead of preventing the site from starting.

If `BaselineApiSecret` isn't set or is invalid, the Child project signs its requests to the Baseline project with its `ApiSecret` and logs a warning. This fallback only works when both projects use the same `ApiSecret`, and will be removed in Deploy 19.

These settings are available from Umbraco Deploy 17.4. `BaselineUrl` replaces the Umbraco Cloud `Upstream` project setting, which is obsolete.

### Edition

The default value for this setting is `Default`, which configures Umbraco Deploy to work according to how most customers are expected to use the product. Umbraco schema, such as Document and Data Types, are serialized to disk as `.uda` files in save operations. These files are checked into source control. They are used to update the schema in the upstream environments via a trigger from your CI/CD pipeline, or automatically when using Umbraco Cloud.

Items managed by editors - content, media and optionally forms, dictionary items and members - are deployed between environments using the transfer and restore options available in the backoffice.

It is possible to use this method for all Umbraco data, by setting the value of this setting to `BackOfficeOnly`. With this in place, all data, including what is typically considered as schema, are available for transfer via the backoffice.

The recommended approach is to leave this setting as `Default`. Use source control and a deployment pipeline to keep structural changes to Umbraco aligned with the code and template updates that use them.

However, some customers prefer the option to use the backoffice for all data transfers. If that is the case, the `BackOfficeOnly` setting will allow this.

### ExcludedEntityTypes <a href="#excludedentitytypes" id="excludedentitytypes"></a>

This setting allows you to exclude a certain type of entity from being deployed. This is **not** recommended to set, but sometimes there may be issues with the way a custom media fileprovider works with your site and you will need to set it for media files. Here is an example:

```json
"ExcludedEntityTypes": ["media-file"],
```

### RelationTypes

This setting allows you to manage how relations are deployed between environments. You will need to specify an alias and a mode for each relation type. The mode can be either:

* `Exclude` - This causes the relation to be excluded and not transferred on deployments
* `Weak` - This causes the relation to be deployed if both content items are found on the target environment
* `Strong` - This requires the content item that is related is set as a dependency, so if anything is added as a relation it would also add it as a dependency

```json
"RelationTypes": {
  "relateParentDocumentOnDelete": "Weak",
  "relateShopItemOnCreate": "Exclude"
},
```

As of Deploy 10.1.2, 11.0.1 and higher, if this setting is left blank, the relation types used for usage tracking are omitted. These relations are rebuilt by the CMS following a save of an item in the target environment and so don't need to be transferred.

If a particular relation type is not listed, it's considered as a "weak" relation.

### ValueConnectors

This setting is used by package creators who want their custom editors to work with Deploy. The packages should be creating this setting automatically. There is a community-driven package that has value connectors for Deploy called [Deploy Contrib](https://github.com/umbraco/Umbraco.Deploy.Contrib).

Here is an example of how the setting can look:

```json
"ValueConnectors": {
  "nuPickers.DotNetCheckBoxPicker": "Umbraco.Deploy.Contrib.Connectors.ValueConnectors.NuPickersValueConnector, Umbraco.Deploy.Contrib.Connectors"
},
```

### Timeout settings <a href="#timeout-settings" id="timeout-settings"></a>

Umbraco Deploy has a few built-in timeouts, which on larger sites might need to be modified. You will usually see these timeouts in the backoffice with an exception mentioning a timeout. It will be as part of a full restore or a full deployment of an entire site. In the normal workflow, you should never hit these timeouts.

There are four settings available relating to backoffice deployment operations:

* `SessionTimeout`
* `SourceDeployTimeout`
* `HttpClientTimeout`
* `DatabaseCommandTimeout`

These timeout settings default to 20 minutes, but if you are transferring a lot of data you may need to increase it.

{% hint style="info" %}
It's important that these settings are added to both the source and target environments in order to work.
{% endhint %}

A fifth timeout setting is available from Umbraco Deploy 9.5 and 10.1, allowing for the adjustment of the maximum time allowed for disk operations such as schema updates.

* `DiskOperationsTimeout`

This setting defaults to 5 minutes.

All of these times are configured using [standard timespan format strings](https://docs.microsoft.com/en-us/dotnet/standard/base-types/standard-timespan-format-strings).

### Batch settings <a href="#batch-settings" id="batch-settings"></a>

Even with appropriate settings of the above timeouts, Deploy's backoffice transfer operations can hit a hard limit imposed by the hosting environment. For Azure, this is around 4 minutes. This will typically only be reached if deploying a considerable amount of items in one go. For example, a media folder with thousands of items can reach this limit.

An error message of "The remote API has returned a response indicating a platform timeout" will be reported.

If encountering this issue, there are two batch settings that can be applied with integer values (for example 500). This will cause Deploy to transfer items in batches, up to a maximum size. This will allow each individual batch to complete within the time available. The higher the value, the bigger the batches.

* `SourceDeployBatchSize` - applies a batch setting for the transfer of multiple selected items to an upstream environment (such as a media folder with many images)
* `PackageBatchSize` - applies a batch setting to the processing of a Deploy "package", which contains all the items selected for a Deploy operation, plus all the determined dependencies and relations

Both settings are obsolete from Umbraco Deploy 17.5 and will be removed in Deploy 19. Version 2 of the [environment API](#environment-api-version) ignores them.

### MaxRequestLength

When Deploy transfers files between unconnected environments (like a non-public local environment), it falls back from fetching/downloading the files to uploading them. This is done in fixed-sized chunks, so multiple files can be combined in a single request or a large file into multiple requests. This setting can specify the size of these chunks **(in bytes)**.

If no value is set, Deploy will create 16MB chunks, unless the [CMS `MaxRequestLength` setting](https://docs.umbraco.com/umbraco-cms/develop-with-umbraco/configuration/runtimesettings) is lower (CMS setting is configured in kilobytes). Setting a value higher than the CMS `MaxRequestLength` (multiplied by 1024) will cause a validation error. Similarly, configuring a value higher than the [server or infrastructure limits](https://docs.umbraco.com/umbraco-cms/develop-with-umbraco/configuration/maximumuploadsizesettings) will result in file transfers failures.

### TransferFormsAsContent <a href="#transfer-forms-data-as-content" id="transfer-forms-data-as-content"></a>

In order for Deploy to handle Forms data as content, you'll need to ensure the `TransferFormsAsContent` setting is set to `true`. To transfer Forms data as schema via .uda files committed to source control, use a value of `false`.

{% hint style="info" %}
On changing this value from `false` to `true`, make sure to remove any `.uda` files for Forms entities that have already been serialized to disk. These will no longer be updated. By deleting them you avoid any risk of them being processed in the future and inadvertently reverting a form to an earlier state.
{% endhint %}

### AllowFormSecurityDeploymentOperations <a href="#allow-form-security-deployment-operations" id="allow-form-security-deployment-operations"></a>

{% hint style="info" %}
The `AllowFormSecurityDeploymentOperations` setting is available from Umbraco Forms Deploy 17.1 and requires Umbraco Forms 17.5 or later. With an earlier Forms version, any value other than `FormsUserConfiguration` makes deploying a new form fail.
{% endhint %}

When a deployment creates a form that's new to the target environment, Umbraco Forms Deploy applies the Forms permissions configured on the target. This setting controls which permissions are applied:

```json
"AllowFormSecurityDeploymentOperations": "None|FormsConfiguration|FormsUserConfiguration"
```

* `None` - no permissions are applied.
* `FormsConfiguration` - the user group permissions configured in Umbraco Forms are applied. These only apply when Forms manages security with user groups, set by the [`ManageSecurityWithUserGroups`](https://docs.umbraco.com/umbraco-forms/developer/configuration#managesecuritywithusergroups) setting.
* `FormsUserConfiguration` (default) - the configured user group permissions are applied, and the deploying user gets their own permissions to the form. Deploy finds the deploying user on the target by email address, which needs the [`ResolveUserInTargetEnvironment`](#resolve-user-in-target-environment) setting. When the user isn't found, only the user group permissions are applied.

The setting doesn't change the permissions of forms that already exist on the target. Permissions aren't transferred from the source environment.

### TransferDictionaryAsContent <a href="#transfer-dictionary-items-as-content" id="transfer-dictionary-items-as-content"></a>

In a similar way, Deploy can be configured to allow for backoffice transfers of dictionary items instead of using files serialized to disk, by setting `TransferDictionaryAsContent` as `true`.

Please see the note above under _TransferFormsAsContent_ on the topic of removing any existing serialized files having changed this value to `true`.

### IgnoreMissingLanguagesForDictionaryItems <a href="#ignore-missing-languages-for-dictionary-items" id="ignore-missing-languages-for-dictionary-items"></a>

When deploying dictionary items, an exception will be thrown if a translation is provided for a language that doesn't exist in the target environment.

Normally this is a useful fail-safe to ensure translations aren't lost in the transfer operation.

If you have deleted languages that have already existing translations, you may want to temporarily remove this check. You can do that by setting this value to `true`.

When this is in place a translation for a language that doesn't exist in the target environment will be ignored. A warning message will be output to the log.

### SetEmptyDictionaryItemsOnTransfer <a href="#set-empty-dictionary-items-on-transfer" id="set-empty-dictionary-items-on-transfer"></a>

When deploying dictionary items, Umbraco Deploy follows the approach used for all content, emptying values that are transferred and set.

If you transfer a dictionary item with an empty translation to another environment that already contains a translation, it will be overwritten.

Set this value to `false` to not overwrite already populated values with empty strings.

### AllowMembersDeploymentOperations and TransferMemberGroupsAsContent <a href="#transfer-members" id="transfer-members"></a>

It's also possible to transfer members and member groups via the backoffice between environments. This is disabled by default as a deliberate decision to make use of the feature needs to be taken, as for most installations it will make sense to have member data created and managed only in production. There are obvious potential privacy concerns to consider too. However, if being able to deploy and restore this information between environments makes sense for the specific workflow of your project, it's a supported scenario.

To enable, you can add or amend the `AllowMembersDeploymentOperations` and `TransferMemberGroupsAsContent` settings.

The `AllowMembersDeploymentOperations` setting can take four values:

* `None` - member deployment operations are not enabled (the default value if the setting is missing)
* `Restore` - restore of members from upstream environments via the backoffice is enabled
* `Transfer` - transfer of members to upstream environments via the backoffice is enabled
* `All` - restore and transfer of members from upstream environments via the backoffice is enabled

With `TransferMemberGroupsAsContent` set to `true`, member groups can also be transferred via the backoffice, and groups identified as dependencies of members being transferred will be automatically deployed.

Please see the note above under _TransferFormsAsContent_ on the topic of removing any existing serialized files having changed this value to `true`.

### ExportMemberGroups <a href="#exporting-member-groups" id="exporting-member-groups"></a>

This setting is to be defined and set to `false` only if you are using an external membership provider for your members. You will not want to export Member Groups that would no longer be managed by Umbraco but by an external membership provider.

Setting `ExportMemberGroups` to `false` will no longer export Member Groups to .uda files on disk. The default for this setting is `true`, as most sites use Umbraco's built-in membership provider and thus will want the membership groups exported.

### ExportUserGroups <a href="#exporting-user-groups" id="exporting-user-groups"></a>

By default, user groups are not exported as schema items unless this is enabled via this configuration. When enabled, user groups can be deployed as schema files between environments. This ensures the name, alias, icon, and permissions (including allowed sections, languages, start content and media) are kept in sync.

Users still need to be assigned to a group, but changes to existing groups can result in giving more permissions to the assigned users. Consider the potential security implications and disable the setting again after the required groups are deployed between environments.

### AllowIgnoreDependenciesOperations <a href="#allow-ignore-dependencies" id="allow-ignore-dependencies"></a>

When restoring/transferring content or other items, Deploy will ensure any dependencies that don't exist on the target environment are included in the operation.

Example: You have a media picker on a content item, that references a media item that doesn't exist on the target environment yet. The media item will be created when transferring only that content. This ensures the target environment doesn't end up with broken dependencies (references/links to other items that don't exist).

When these dependencies are ignored only the selected item(s) are restored/transferred. This allows more control over what is included in the operation. Ignoring dependencies can also help resolve deployment issues with a large amount of content, media, or other items.

You can configure which operations are allowed to ignore dependencies when these are performed in the backoffice. Ignoring dependencies can result in deployment errors (like parent items that aren't included) or content with broken dependencies.

* `None` - ignoring dependencies is not allowed (the default value if the setting is missing)
* `Restore` - dependencies can only be ignored when restoring from upstream environments
* `Transfer` - dependencies can only be ignored when transferring upstream environments
* `All` - dependencies can be ignored when restoring from and transferring to upstream environments

### IgnoreBrokenDependenciesBehavior <a href="#ignore-broken-dependencies" id="ignore-broken-dependencies"></a>

When restoring or transferring content, Umbraco Deploy will make checks to ensure that any dependent content, media or other items are either present in the target environment, or can be deployed from the source environment.

For example, you may have a media picker on a content item, referencing media that has been deleted or is in the recycle bin. In this situation the dependency won't be available in the target environment.

Deploy can halt at this point, so you get an error and the deployment won't complete until the issue is resolved. To fix, you would need to remove the reference to the deleted media item.

Alternatively, you can configure Deploy to ignore these issues and proceed with the transfer operation without warning.

To configure the behavior you prefer, amend this value to either `None`, `Transfer`, `Restore` or `All`.

For example, using the following settings, you will have an installation that ignores broken dependencies when restoring from an upstream environment. It will however still prevent deployment and report any dependency issues when attempting a transfer to an upstream environment.

```json
"IgnoreBrokenDependenciesBehavior": "Restore",
```

When configuring for Deploy 9, an additional `IgnoreBrokenDependencies` setting existed that took a value of `true` or `false`. To achieve the same result as the example above, the following configuration was required:

```json
"IgnoreBrokenDependencies": true,
"IgnoreBrokenDependenciesBehavior": "Restore",
```

### Memory cache reload <a href="#memory-cache-reload" id="memory-cache-reload"></a>

Some customers have reported intermittent issues related to Umbraco's memory cache following deployments, which are resolved by a manual reload of the cache via the _Settings > Published Status > Caches_ dashboard. If you are running into such issues and are able to accommodate a cache clear after deployment, this workaround can be automated via the following setting:

```json
"ReloadMemoryCacheFollowingDiskReadOperation": true,
```

By upgrading to the most recent available version of the CMS major you are running, you'll be able to benefit from the latest bug fixes and optimizations in this area. That should be your first option if encountering cache related issues. Failing that, or if a CMS upgrade is not an option, then this workaround can be considered.

### Deployment of culture & hostnames settings <a href="#deployment-of-culture--hostnames-settings" id="deployment-of-culture--hostnames-settings"></a>

Culture and hostname settings, defined per content item for culture invariant content, are not deployed between environments by default. They can be opted into via configuration.

```json
"AllowDomainsDeploymentOperations": "None|Culture|AbsolutePath|Hostname|All",
```

To enable this, set the configuration value as appropriate for the types of domains you want to allow:

* `Culture` - the language setting for the content, defined under "Culture"
* `AbsolutePath` - values defined under "Domains" with an absolute path, e.g. "/en"
* `Hostname` - values defined under "Domains" with a full host name, e.g. "en.mysite.com"

Combinations of settings can be applied, e.g. `Hostname,AbsolutePath`.

### Deployment of public access settings <a href="#deployment-of-public-access-settings" id="deployment-of-public-access-settings"></a>

When deploying content items, public access rules based on member groups are transferred. You can amend this behavior using this setting.

```json
"AllowPublicAccessDeploymentOperations": "None|AddOrUpdate|Remove|All",
```

* `None` - no public access rules will be transferred
* `AddOrUpdate` - public access rules added or updated in a source environment will be transferred to the destination
* `Remove` - public access rules removed a source environment will be removed in the destination
* `All` - all public access information will be transferred

`AddOrUpdate` is the default setting used if no value is configured.

### Deployment of webhooks <a href="#deployment-of-webhooks" id="deployment-of-webhooks"></a>

Webhooks may be considered environment specific or schema information that you would like to synchronize between environments. As such, by default, Umbraco Deploy does not include webhooks in schema deployment operations.

```json
"AllowWebhooksDeploymentOperations": "None|All",
```

If you would like you include them you can adjust this setting:

* `None` - webhooks are not deployed and are expected to be managed independently in each environment
* `All` - webhooks included in schema deployments

### Deployment of trashed content <a href="#deployment-of-trashed-content" id="deployment-of-trashed-content"></a>

Specifies options for handling trashed content (documents, media and members) on export or import:

```json
"TrashedContentDeploymentOperations": "None|Export|Import|All"
```

You can amend this behavior using this setting:

* `None` - trashed content will not be exported or imported
* `Export` - trashed content will be included in an export
* `Import` - trashed content will be processed and moved to the recycle bin on import
* `All` - trashed content will be included in an export, processed and moved to the recycle bin on import

### PostDeploySchemaOperation <a href="#post-deploy-schema-operation" id="post-deploy-schema-operation"></a>

After the schema is deployed from the files on disk, the current environment might still have items that don't have corresponding files on disk. You can automatically perform an operation after a schema deployment to align this:

* `None` - no operation is performed
* `CleanSchema` - items that don't have a corresponding file on disk will be deleted
* `ExtractSchema` - all items will be written to files on disk

A common use case is to configure `CleanSchema` on local/development environments. Deleted schema items will then be cleaned automatically, ensuring they aren't re-created when an environment writes the item back and deploys the changes. Take caution when using this value on a live environment, as missing schema files can result in additional deletions. Deleting a Document Type, for example, will also delete all content using that type.

### DiskMode <a href="#disk-mode" id="disk-mode"></a>

Determines whether Deploy writes to its folder on disk (`umbraco/Deploy`). The available values are:

* `ReadWrite` - Deploy writes `.uda` files, trigger files, and status files to disk (the default value if the setting is missing).
* `ReadOnly` - Deploy doesn't write to disk, and the `.uda` files in the deployed build are the only source of schema.

Use `ReadOnly` when you deploy a published build, for example from a CI/CD pipeline or as a container image. In this mode:

* Saving schema items doesn't write `.uda` files, and Deploy doesn't write any status files. The status of the last operation is kept in memory instead.
* Trigger files aren't processed. Use [`StartupOperations`](#startup-operations) to deploy the schema on startup.
* Imports only include content, and the schema options are hidden in the import dialog.
* Exporting schema, the file actions in the schema comparison dashboard, and the `deploy-export` trigger return an error.

Deploy also overrides the following settings and logs a single entry at startup listing them:

* [`PostDeploySchemaOperation`](#post-deploy-schema-operation) - `ExtractSchema` is changed to `None`. `CleanSchema` is still allowed, as it only reads from disk.
* [Import on startup](#import-on-startup) - `FileAction` is changed to `None`, so the imported files are kept.
* Schema and content package migrations are disabled, unless the CMS `AllowComponentOverrideOfRunSchemaAndContentMigrations` setting is `false`.

Changing this setting requires a restart. The setting is available from Umbraco Deploy 17.4.

### StartupOperations <a href="#startup-operations" id="startup-operations"></a>

Runs schema operations in the background after the site has started, without the need for a trigger file. The available values are:

* `None` - no operations are run (the default value if the setting is missing).
* `DeploySchema` - the schema is deployed from the `.uda` files on disk.
* `CleanSchema` - schema items that don't have a corresponding file on disk are deleted.

Combine the values to run both operations, for example `DeploySchema, CleanSchema`. The schema is always deployed before it's cleaned, and cleaning is skipped when the schema deployment didn't complete. Take the same caution with `CleanSchema` as described for [`PostDeploySchemaOperation`](#post-deploy-schema-operation).

The operations never run at the same time as another deployment on the same or another server. They wait up to the [`DiskOperationsTimeout`](#timeout-settings) for a running deployment to complete.

Changing this setting requires a restart. The setting is available from Umbraco Deploy 17.4.

### EnvironmentApiVersion <a href="#environment-api-version" id="environment-api-version"></a>

{% hint style="info" %}
The `EnvironmentApiVersion` setting is available from Umbraco Deploy 17.5.
{% endhint %}

Sets the version of the API that this environment uses to transfer to and restore from other environments. It's also the lowest version the environment accepts from them. The available values are:

* `V1` - the requests of an operation share a session that is kept on one server (the default value if the setting is missing). The environment switches to version 2 by itself for a remote environment that requires it.
* `V2` - no session is kept on a single server, so the requests of an operation can reach different servers. The environment refuses version 1 requests.

Use `V2` on a load-balanced environment that doesn't use sticky sessions (session affinity). On Umbraco Cloud, `V2` is the default for environments with load balancing enabled, unless you set the value yourself.

Every environment that transfers to or restores from an environment set to `V2` must run Deploy 17.5 or later. An environment on an earlier version gets an error that asks to upgrade.

Version 2 ignores the [batch settings](#batch-settings), because it applies a transfer or restore in one step.

Version 2 keeps the files of a running operation in the location set with [`OperationFileStore`](#operation-file-store).

### OperationFileStore <a href="#operation-file-store" id="operation-file-store"></a>

{% hint style="info" %}
The `OperationFileStore` setting is available from Umbraco Deploy 17.5.
{% endhint %}

Determines where version 2 of the [environment API](#environment-api-version) keeps the files of a running operation, such as transferred files and packages. The available values are:

* `FileSystem` - the files are kept in the `umbraco/Data/TEMP/DeployOperations` folder (the default value if the setting is missing).
* `Database` - the files are kept in the database.

The servers of a load-balanced environment must be able to read each other's operation files, because the requests of an operation reach different servers. With `FileSystem`, the servers need to share this folder. That's the case for the instances of a scaled-out Azure App Service and for load-balanced Umbraco Cloud environments. Use `Database` when the servers share the database, but not this folder.

The setting only moves the operation files:

* The media folder must still be shared between the servers or stored in blob storage.
* Imports and exports use the temporary files of Umbraco CMS. Set the CMS [`Umbraco:CMS:Hosting:TemporaryFileUploadLocation`](https://docs.umbraco.com/umbraco-cms/develop-with-umbraco/configuration/hostingsettings) setting to a folder that all servers can reach.

Changing this setting requires a restart.

### PreferLocalDbConnectionString

When using Umbraco Deploy with Umbraco Cloud, a development database is automatically created when restoring a project into a local environment for the first time.

The default CMS database provider for new installs is SQLite (since version 10).

If you would prefer to use SQL Server LocalDb when it's available on your local machine, set this value to `true`. If LocalDB isn't reported as being available by Umbraco, it will fallback to using a SQLite database instead.

```json
"PreferLocalDbConnectionString": true
```

### MediaFileChecksumCalculationMethod <a href="#media-file-checksum-calculation-method" id="media-file-checksum-calculation-method"></a>

Deploy will do comparisons between the entities in different environments to determine if they match and decide whether to include them in the operation. By default, for media files, a check is made on a portion of the initial bytes of the file.

This corresponds to the default setting of `PartialFileContents`.

If a lot of files need to be checked, this can be slow, and a faster option is available that uses the file metadata. The only downside of changing this option is a marginally increased chance of Deploy considering a media file hasn't changed when it has. This would omit it from the deployment.

To use this method, set the value to `Metadata`.

### NumberOfSignaturesToUseAllRelationCache <a href="#number-of-signatures-to-use-all-relation-cache" id="number-of-signatures-to-use-all-relation-cache"></a>

When reviewing a set of items for a deployment operation, Deploy will retrieve and include relations. It does this either via single database lookups, or by bringing all relations into memory in one step, and retrieving them from there.

For small deployment operations, the former is the more optimal approach. It gets slow though when the number of items being transferred is large.

The cut-off before switching methods is set by this configuration value, and it defaults to an operation size of `100` items.

### ContinueOnMediaFilePathTooLongException <a href="#ignore-media-file-path-too-long-exception" id="ignore-media-file-path-too-long-exception"></a>

When restoring between different media systems exceptions can occur due to file paths. They can happen between a local file system and a remote system based on blob storage. What is accepted on one system may be rejected on another as the file path is too long. Normally this will only happen for files with particularly long names.

If you are happy to continue without throwing exceptions in these instances you can set this value to `true`. For example, this may make sense if restoring to a local or development environment. If this is done such files will be skipped, and although the media item will exist there will be no associated file.

### SuppressCacheRefresherNotifications <a href="#suppress-cache-refresher-notifications" id="suppress-cache-refresher-notifications"></a>

When a Deploy operation completes, cache refresher notifications are fired. These are used to update Umbraco's cache and search index.

In production this setting shouldn't be changed from it's default value of `false`, to ensure these additional data stores are kept up to date.

If attempting a one-off, large transfer operation, before a site is live, you could set this value to `true`. That would omit the firing and handling of these notifications and remove their performance overhead. Following which you would need to ensure to rebuild the cache and search index manually via the backoffice _Settings_ dashboards.

### ResolveUserInTargetEnvironment <a href="#resolve-user-in-target-environment" id="resolve-user-in-target-environment"></a>

With this setting assigned a value of `true`, Umbraco Deploy will attempt to resolve users when transfers are made to new environments.

Users and user groups are maintained separately in different environments, so it isn't always the case that an editor has accounts across all environments. When an account exists matching by email address, Deploy will associate the changes made in upstream environments with the user that initiated the transfer. Allowing the expected information about save and publish operations to be available in the audit log of the environment where the data was transferred.

When the setting is set to `false`, or a matching account isn't found, the audit records will be associated with the super-user administrator account.

### Suspensions <a href="#suspensions" id="suspensions"></a>

Deploy operations suspend scheduled publishing, Examine indexing, document cache and/or signature database update events by default. You can amend this behavior for all supported or specific operations using these settings.

Each setting within this section represents a Deploy operation. For each, the suspensions that are carried out can be amended with one or more of following values:

* `DiskRead` - `None, ScheduledPublishing, Examine, DocumentCache, All`
* `PartialRestore` - `None, ScheduledPublishing, Examine, DocumentCache, All`
* `Restore` - `None, ScheduledPublishing, Examine, DocumentCache, Signatures, All`
* `Deploy` - `None, ScheduledPublishing, All`
* `Import` - `None, ScheduledPublishing, Examine, DocumentCache, All`
* `Export` - `None, ScheduledPublishing, All`

The default value for all suspension settings is `All`.

So for example if you wanted to remove Examine indexing suspension and resumption during partial restore operations, you could set the following:

```json
"Suspensions": {
  "PartialRestore": "ScheduledPublishing, DocumentCache"
},
```

It's also possible to set the values for all operations by setting `Suspensions` to a value instead of an object, for example:

```json
"Suspensions": "ScheduledPublishing, DocumentCache, Signatures",
```

If you prefer configuration in code, operators overloads on the settings class make this process straightforward, as shown in the following example:

```csharp
using Umbraco.Cms.Core.Composing;
using Umbraco.Deploy.Core.Configuration.DeployConfiguration;

internal sealed class DeploySuspensionsComposer : IComposer
{
    public void Compose(IUmbracoBuilder builder)
        => builder.Services.Configure<DeploySettings>(options =>
        {
            // No suspensions during import
            options.Suspensions.Import = SuspensionOptions.None;

            // No Examine suspensions on all operations (using bitwise negation operator)
            options.Suspensions &= ~SuspensionOptions.Examine;

            // Add scheduled publishing suspension to all operations
            options.Suspensions |= SuspensionOptions.ScheduledPublishing;
        });
}
```

### HideConfigurationDetails <a href="#hide-configuration-details" id="hide-configuration-details"></a>

If set to `true` the configuration details shown on the setting's dashboard will be hidden.

### HideVersionDetails <a href="#hide-version-details" id="hide-version-details"></a>

If set to `true` the version details shown on the setting's dashboard will be hidden.

### ValidateDependenciesOnImport <a href="#validate-dependencies-on-import" id="validate-dependencies-on-import"></a>

A default notification handler for the `ValidateArtifactImportNotification` is registered by Deploy that:

* Adds warnings for dependencies that must match exactly, and are both not in the import and not with matching checksums in the target environment
* Adds warnings for all remaining content dependencies and errors for all schema dependencies that don't exist in the import

To avoid this handler from being registered, you can set this setting to `false`.

### Import on startup <a href="#import-on-startup" id="import-on-startup"></a>

Deploy can [import content and/or schema previously exported from another Umbraco installation on start-up](../deployment-workflow/import-export/import-on-startup.md). Change the `Umbraco:Deploy:ImportOnStartup` settings to customize it. This is directly below the `Deploy` section and not nested below `Settings`:

* `Enabled` - this feature is enabled by default, but can be disabled (for example, to prevent importing on specific environments).
* `Files` - the files that are imported on start-up (relative to the project content root, defaults to `umbraco\Deploy\import-on-startup.zip`), which are checked individually (files that do not exist are skipped and a warning will be logged).
* `FileAction` - `None` will leave the file on disk (and potentially import it again on the next start-up), `Archive` renames the file to end with `.imported` and `Delete` (the default) will remove the file on successful import.
* `WarningsAsErrors` - indicates whether warnings should be considered as errors.
* `EntityTypes` - sets the entity types to import. The default import validation will return warnings for entity types in the ZIP archive that are skipped due to this setting.
* `Cultures` - the ISO codes of content variants that should be imported.
* `Username` - the email address of the user that performs the import (used for auditing), uses the 'super-user' administrator account if not set.

## Configuration via code

### Webhook Events

Umbraco Deploy can optionally register events that you can use with Umbraco webhooks. You can add them via code, using the extension method provided for this purpose. The following example shows how you can use this within a composer.

```csharp
using Umbraco.Cms.Core.Composing;
using Umbraco.Deploy.Infrastructure.Extensions;

internal sealed class DeployWebhookEventsComposer : IComposer
{
    public void Compose(IUmbracoBuilder builder)
        => builder.WebhookEvents().AddDeploy(deployBuilder => deployBuilder.AddTask());
}
```

With that in place you should see two new events available that you can use in creating your webhooks.

* Deploy operation was completed
* Deploy operation failed

An example of the payload sent is shown below:

```json
{
  "Id": "dc93c9ec-fbc9-4be4-91ad-f195e0c12f43",
  "WorkItemType": "DiskReadWorkItem",
  "Environment": {
    "Name": "Live",
    "Uri": "https://localhost:44309"
  },
  "Result": "Completed",
  "Duration": "00:00:00.8125947",
  "Udis": [
    "umb://document-type/a0b5933193b8460c8eda57408f088a2e"
  ]
}
```
