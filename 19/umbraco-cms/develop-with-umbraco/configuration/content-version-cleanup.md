# Content Version Cleanup

A new version is created whenever you save and publish a content item in Umbraco. This is how you can roll back to a previous version. Each published version stores a record in the database, not only for the version but also for each content item property for that version. In a multi-lingual site, further rows are added for every culture variation. Over time this amount of data can build and swallow up the capacity of your SQL Server and slow the performance of the Umbraco backoffice.

## How it works

Content version cleanup runs as a scheduled job every hour. The job only deletes versions when `EnableCleanup` is set to `true`.

{% hint style="info" %}
`EnableCleanup` defaults to `false` when it is not set in the configuration. Projects created with the `dotnet new umbraco` template set it to `true` in `appsettings.json`.
{% endhint %}

Each time the job runs, it checks how old each content version is. Two settings divide the version history into three stages:

| Version age | What happens | Controlled by |
| --- | --- | --- |
| Up to `KeepAllVersionsNewerThanDays` (default: 7 days) | All versions are kept. | `KeepAllVersionsNewerThanDays` |
| Between `KeepAllVersionsNewerThanDays` and `KeepLatestVersionPerDayForDays` (default: 7–90 days) | The latest version saved on each day is kept. Earlier versions from that day are deleted. | `KeepLatestVersionPerDayForDays` |
| Older than `KeepLatestVersionPerDayForDays` (default: 90 days) | All versions are deleted. | `KeepLatestVersionPerDayForDays` |

Both settings count days from the date a version was created. `KeepLatestVersionPerDayForDays` is not added to `KeepAllVersionsNewerThanDays`.

Ages are measured in elapsed time from when the version was saved. For example, a version stays in the "keep all" stage until 7 × 24 hours have passed. When keeping the latest version per day, versions are grouped by calendar day in UTC. On a server in UTC+1, a version saved at 00:30 local time belongs to the previous day.

The following versions are never deleted, regardless of age:

* The current draft version.
* The currently published version.
* Versions marked as **Prevent cleanup**. See [Prevent cleanup of important versions](#prevent-cleanup-of-important-versions).
* All versions of content based on a Document Type set to **Prevent cleanup**. See [Overriding global settings](#overriding-global-settings).

### Example

An editor publishes a page five times on 1 March: at 09:00, 11:00, 13:00, 15:00, and 17:00. The page is published again on 2 March, so none of the 1 March versions is the current or published version. With the default settings:

* On 5 March, all five versions are kept, because they are less than 7 days old.
* On 10 March, only the 17:00 version is kept. The four earlier versions from 1 March are deleted.
* On 1 June, the 17:00 version is also deleted, because it is more than 90 days old.

{% hint style="info" %}
With the default settings, you can roll back to:

* Any version from the last 7 days.
* The latest version saved on each day in the last 90 days.
* Any version marked as **Prevent cleanup**.

The **History** box on the **Info** tab works as an audit log. Cleanup does not clear it, so it still lists entries for deleted versions.
{% endhint %}

The feature can be configured in the `appSettings.json`:

```json
{
  "Umbraco": {
    "CMS": {
      "Content": {
        "ContentVersionCleanupPolicy": {
          "EnableCleanup": true,
          "KeepLatestVersionPerDayForDays": 90,
          "KeepAllVersionsNewerThanDays": 7
        }
      }
    }
  }
}
```

To change the defaults for the whole site, see [ContentSettings](contentsettings.md#content-version-cleanup-policy). To change them for a single Document Type, see [Overriding global settings](#overriding-global-settings).

To keep cleanup enabled but protect specific versions, see [Prevent cleanup of important versions](#prevent-cleanup-of-important-versions).

Each cleanup run processes up to 50,000 eligible versions by default. Any remaining versions are cleaned up in later runs. To change this limit, see [Maximum versions to delete per run](contentsettings.md#maximum-versions-to-delete-per-run).

Cleanup deletes database rows, but it does not shrink database files or rebuild indexes. Upgraded sites with a long version history may need these tasks. Add them to your regular database maintenance plan if they are not already part of it.

## Overriding global settings

You can override the global settings for a specific Document Type:

1. Go to the **Settings** section.
2. Open the Document Type.
3. Go to the **Settings** workspace view.
4. In the **History cleanup** group, do one of the following:
    * Turn on **Prevent cleanup** to keep all versions of content based on this Document Type.
    * Enter values in **Keep all versions newer than days** and **Keep latest version per day for days**. Leave a field empty to use the global setting.
5. Click **Save**.

<figure><img src="../../.gitbook/assets/prevent-cleanup.png" alt="Content Version Cleanup - Document Type overrides"><figcaption><p>Content Version Cleanup - Document Type overrides</p></figcaption></figure>

For Element Types, the **History cleanup** settings are only available when **Allow in Library** is turned on in the **Structure** view. The settings then apply to Elements in the **Library** section.

## Prevent cleanup of important versions

You can mark specific versions as **Prevent cleanup** so they are never removed.

1. Go to the **Content** section and open the document. For an Element, go to the **Library** section and open the Element.
2. Open the **Rollback** dialog in one of these ways:
    * On the **Info** tab, click **Rollback** in the **History** box.
    * Select **…** next to the document name, then select **Rollback…**.

  <figure><img src="../../.gitbook/assets/prevent-cleanup-part-1.png" alt="Rollback button in the History box on the Info tab"><figcaption>Info tab, History box with Rollback button</figcaption></figure>

3. Click **Prevent cleanup** next to each version you want to keep. The change is saved immediately.

  <figure><img src="../../.gitbook/assets/prevent-cleanup-part-2.png" alt="Prevent cleanup buttons in the Rollback dialog Versions list"><figcaption>Rollback dialog - Versions list</figcaption></figure>

To allow cleanup of a version again, click **Enable cleanup** next to it.

{% hint style="info" %}
The **Rollback** option is only available to users with the **Rollback** permission.
{% endhint %}
