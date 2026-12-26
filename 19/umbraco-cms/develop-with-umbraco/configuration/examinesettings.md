---
description: "Information on the Examine settings section"
---

# Examine settings

Since the majority of Examine configuration takes place in code, this section is small and contains two settings: `LuceneDirectoryFactory` and `ZeroDowntimeIndexing`.

{% hint style="warning" %}
On Umbraco Cloud, the `LuceneDirectoryFactory` setting and the index location are managed for you. Don't change them on a Cloud project. It can cause unexpected behavior.
{% endhint %}

This section has a default value, and does not need to be configured, configuring Examine might look something like this:

```json
"Umbraco": {
  "CMS": {
    "Search": {
        "Examine": {
          "LuceneDirectoryFactory": "Default",
          "ZeroDowntimeIndexing": false
        }
    }
  }
}
```

## LuceneDirectoryFactory

This setting allows you to change the behavior of the `ExamineIndexes` directory.

This is how Examine is configured by default. There are three types of Lucene directory factories:

* `Default` - Stores the indexes in `umbraco/Data/TEMP/ExamineIndexes` in the project's content root. Use this on a single server with a local file system.
* `SyncedTempFileSystemDirectoryFactory` - Works on a copy of the indexes in the temporary folder of the process. Changes are replicated back to main storage in `umbraco/Data/TEMP/ExamineIndexes`. Use this when main storage is on a remote or shared file system, for example on the backoffice server in a load-balanced setup.
* `TempFileSystemDirectoryFactory` - Stores the indexes only in the temporary folder of the process. Use this when the indexes must not be stored with the site files, for example on scalable front-end servers.

For the recommended setting on each server in a load-balanced setup, see [Load Balancing Azure Web Apps](../../run-in-production/infrastructure-and-ops/server-setup/load-balancing/azure-web-apps.md) and [Examine directory factory options](../../run-in-production/infrastructure-and-ops/server-setup/load-balancing/file-system-replication.md#examine-directory-factory-options).

The temporary folder is the one returned by .NET's `Path.GetTempPath()`. Umbraco stores the indexes in an `ExamineIndexes/{hash}` subfolder, where the hash is based on the site name and application ID.

## ZeroDowntimeIndexing

When set to `true`, search keeps working while an index is rebuilt. The default is `false`.

Each built-in index is stored as two physical indexes. One is active and serves searches. A rebuild writes to the other one.

When the rebuild completes, Umbraco checks the new index. If it is healthy, Umbraco switches searches to it and clears the old one. If it is empty or not healthy, Umbraco cancels the switch and logs a warning. The existing index keeps serving searches.

Umbraco reads this setting at startup. Restart the site after changing it.

## Change the index location

The `LuceneDirectoryFactory` setting doesn't change the folder path, and no other setting does. To change the main storage folder, register a custom implementation of Examine's `IApplicationRoot` service.

The custom folder replaces `umbraco/Data/TEMP/ExamineIndexes` for the `Default` and `SyncedTempFileSystemDirectoryFactory` options. It doesn't affect the temporary folder. `TempFileSystemDirectoryFactory` and the local copy used by `SyncedTempFileSystemDirectoryFactory` always use the temporary folder.

1. Create a class that implements `IApplicationRoot`:

{% code title="CustomExamineApplicationRoot.cs" %}
```csharp
using Examine;

namespace MyProject;

public class CustomExamineApplicationRoot : IApplicationRoot
{
    // Replace with the absolute path of the folder you want to use.
    public DirectoryInfo ApplicationRoot => new("/var/umbraco/ExamineIndexes");
}
```
{% endcode %}

2. Register the class in a composer:

{% code title="ExamineIndexLocationComposer.cs" %}
```csharp
using Examine;
using Umbraco.Cms.Core.Composing;
using Umbraco.Cms.Core.DependencyInjection;
using Umbraco.Cms.Search.Provider.Examine.DependencyInjection;

namespace MyProject;

[ComposeAfter(typeof(ExamineSearchProviderComposer))]
public class ExamineIndexLocationComposer : IComposer
{
    public void Compose(IUmbracoBuilder builder)
        => builder.Services.AddSingleton<IApplicationRoot, CustomExamineApplicationRoot>();
}
```
{% endcode %}

{% hint style="info" %}
The `[ComposeAfter]` attribute makes sure your registration replaces the one Umbraco adds.
{% endhint %}

{% hint style="warning" %}
Each site and each server needs its own index folder. Don't use the same folder for two sites, or for two instances in a load-balanced setup.
{% endhint %}

Existing indexes aren't moved to the new folder. Move the index files yourself, or [rebuild the indexes](../search/backoffice.md#rebuilding-an-index) after the change.

Umbraco creates the folder if it doesn't exist. Each index is stored in a subfolder named after the index, for example `Umb_PublishedContent`. When `ZeroDowntimeIndexing` is enabled, each index uses two subfolders, for example `Umb_PublishedContent_a` and `Umb_PublishedContent_b`.

## Related articles

* [Umbraco in Load Balanced Environments](../../run-in-production/infrastructure-and-ops/server-setup/load-balancing/README.md)
* [Examine directory factory options](../../run-in-production/infrastructure-and-ops/server-setup/load-balancing/file-system-replication.md#examine-directory-factory-options)
* [Load Balancing Azure Web Apps](../../run-in-production/infrastructure-and-ops/server-setup/load-balancing/azure-web-apps.md)
* [The Examine Search Provider](../search/examine-search-provider.md)
