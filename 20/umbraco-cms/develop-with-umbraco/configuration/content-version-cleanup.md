---
description: >-
  Automatically delete old content versions, and set rules for which versions to
  keep for the whole site or per Document Type.
---

# Content Version Cleanup

A new version is created whenever you save or publish a content item in Umbraco. This is how you can roll back to a previous version. Each version is stored in the database, together with the value of every property. In a multilingual site, further rows are added for every culture. Over time this data can fill up your database and slow down the backoffice.

Content version cleanup deletes old versions. You decide which versions to keep with a set of rules, for the whole site or per Document Type.

## How it works

Cleanup is enabled by default. To keep all versions, set `EnableCleanup` to `false`:

{% code title="appsettings.json" %}
```json
{
  "Umbraco": {
    "CMS": {
      "Content": {
        "ContentVersionCleanupPolicy": {
          "EnableCleanup": false
        }
      }
    }
  }
}
```
{% endcode %}

{% hint style="warning" %}
Upgrading from Umbraco 19 or earlier? Cleanup was disabled there unless `EnableCleanup` was set to `true`. See [Upgrade from Umbraco 19](#upgrade-from-umbraco-19) before you upgrade.
{% endhint %}

A scheduled job runs every hour:

* A full cleanup runs once a day, and the first time the job runs after the site starts. It applies the rules to every document and element.
* The runs in between only look at content with rules in hours, because no other rule needs to be checked more often.

This means that a version can stay up to a day longer than its rules say. Changing the rules of a Document Type can also take up to a day to have full effect.

The following versions are never deleted:

* The current draft version.
* The currently published version.
* Versions marked as **Prevent cleanup**. See [Prevent cleanup of important versions](#prevent-cleanup-of-important-versions).
* All versions of content based on a Document Type set to **Prevent cleanup**. See [Set rules for a Document Type](#set-rules-for-a-document-type).

Cleanup deletes database rows, but it does not shrink database files or rebuild indexes. Upgraded sites with a long version history may need these tasks. Add them to your regular database maintenance plan if they are not already part of it.

## Rules

There are two kinds of rules, each available for six periods:

| Period | Keep the newest | Keep within |
| --- | --- | --- |
| Every version | `KeepLast` | `KeepWithin` |
| Hourly | `KeepHourly` | `KeepWithinHourly` |
| Daily | `KeepDaily` | `KeepWithinDaily` |
| Weekly | `KeepWeekly` | `KeepWithinWeekly` |
| Monthly | `KeepMonthly` | `KeepWithinMonthly` |
| Yearly | `KeepYearly` | `KeepWithinYearly` |

A version is kept when **any** rule keeps it. Adding a rule never causes more versions to be deleted. The rules are applied to each document or element separately.

### Keep the newest

These rules take a number and guarantee a minimum number of versions, whatever their age. `KeepLast: 10` keeps the 10 newest versions. `KeepDaily: 14` keeps the newest version of each of the last 14 days that have a version, even if those days are years ago.

* `0` turns the rule off.
* `-1` keeps the newest version of every period. For `KeepLast`, it keeps every version.

If an item has fewer periods than the number you set, its oldest version is kept as well.

### Keep within

These rules take a period of time, counted back from the moment the cleanup runs. `KeepWithin: "P7D"` keeps every version from the last 7 days. `KeepWithinDaily: "P90D"` keeps the newest version of each day in the last 90 days.

The period is written as an ISO 8601 duration of years, months, days, and hours:

| Value | Meaning |
| --- | --- |
| `P7D` | 7 days |
| `P1Y6M` | 1 year and 6 months |
| `PT12H` | 12 hours |
| `P1DT12H` | 1 day and 12 hours |
| `P0D` | Turns the rule off |

Weeks, minutes, and seconds are not supported.

Except for `KeepWithin`, these rules also keep the oldest version of an item while it is inside the period.

### Days, weeks, months, and years

Periods are in UTC, and weeks are ISO weeks that start on Monday. On a server in UTC+1, a version saved at 00:30 local time belongs to the previous day.

The current draft, the published version, and versions marked as **Prevent cleanup** count towards the rules like any other version.

### Default rules

Without any configuration, two rules are active:

* `KeepWithin` is 7 days, so every version from the last 7 days is kept.
* `KeepWithinDaily` is 90 days, so the newest version of each day in the last 90 days is kept.

#### Example

A page was created on 1 February. An editor publishes it five times on 1 March: at 09:00, 11:00, 13:00, 15:00, and 17:00. The page is published again on 2 March, so none of the 1 March versions is the current or published version. With the default rules:

* On 5 March, all five versions are kept, because they are less than 7 days old.
* On 10 March, only the 17:00 version is kept. The four earlier versions from 1 March are deleted.
* On 1 June, the 17:00 version is also deleted, because it is more than 90 days old.

With `KeepLast: 10` added, all of these versions are kept until the page has 10 newer ones.

{% hint style="info" %}
The **History** box on the **Info** tab works as an audit log. Cleanup does not clear it, so it still lists entries for deleted versions.
{% endhint %}

## Set rules for the whole site

Set the global rules in `appsettings.json`:

{% code title="appsettings.json" %}
```json
{
  "Umbraco": {
    "CMS": {
      "Content": {
        "ContentVersionCleanupPolicy": {
          "KeepLast": 10,
          "KeepWithin": "P7D",
          "KeepWithinDaily": "P90D",
          "KeepWithinMonthly": "P1Y"
        }
      }
    }
  }
}
```
{% endcode %}

See [ContentSettings](contentsettings.md#content-version-cleanup-policy) for all settings, including the maximum number of versions to delete per run.

An invalid value, such as `-2` or `P2W`, stops the site from starting. The error message names the setting.

## Set rules for a Document Type

Every rule can be overridden for a Document Type. Each rule is looked up separately, and the last of these that sets it is used:

1. The global rules.
2. The rules set on the Document Type in the backoffice.
3. The `ContentTypes` section in the configuration.
4. Rules set in code.

### In the backoffice

1. Go to the **Settings** section.
2. Open the Document Type.
3. Go to the **Settings** workspace view.
4. In the **History cleanup** group, do one of the following:
    * Turn on **Prevent cleanup** to keep all versions of content based on this Document Type.
    * Expand a period and change **Keep the newest** or **Keep within**. Select **Inherit** to use the global rule, **Off** to turn the rule off, or **Custom** to enter a value.
5. Click **Save**.

<figure><img src="../../.gitbook/assets/content-version-cleanup-document-type.png" alt="History cleanup rules of a Document Type, with a row per period"><figcaption><p>History cleanup rules of a Document Type</p></figcaption></figure>

Rules marked **Set in configuration** come from the configuration or code, and can't be changed in the backoffice.

For Element Types, the **History cleanup** settings are only available when **Allow in Library** is turned on in the **Structure** view. The settings then apply to Elements in the **Library** section.

### In the configuration

Add the alias of the Document Type to `ContentTypes`:

{% code title="appsettings.json" %}
```json
"ContentVersionCleanupPolicy": {
  "ContentTypes": {
    "article": {
      "PreventCleanup": false,
      "KeepWithinDaily": "P1Y",
      "KeepYearly": -1
    },
    "legalNotice": {
      "PreventCleanup": true
    }
  }
}
```
{% endcode %}

Setting `PreventCleanup` to `false` stops editors from preventing cleanup for that Document Type in the backoffice.

To keep every version by default and only clean up specific Document Types, set `KeepLast` to `-1` globally and override it:

{% code title="appsettings.json" %}
```json
"ContentVersionCleanupPolicy": {
  "KeepLast": -1,
  "ContentTypes": {
    "article": {
      "KeepLast": 10
    }
  }
}
```
{% endcode %}

### In code

The settings of a Document Type are named options, with its alias as the name:

{% code title="VersionCleanupComposer.cs" %}
```csharp
using Microsoft.Extensions.DependencyInjection;
using Umbraco.Cms.Core.Composing;
using Umbraco.Cms.Core.Configuration.Models;
using Umbraco.Cms.Core.DependencyInjection;
using Umbraco.Cms.Core.Models;

namespace MySite;

public class VersionCleanupComposer : IComposer
{
    public void Compose(IUmbracoBuilder builder)
        => builder.Services.Configure<ContentTypeVersionCleanupPolicySettings>("article", settings =>
        {
            settings.PreventCleanup = false;
            settings.KeepLast = 10;
            settings.KeepWithinDaily = new CalendarDuration(years: 1, months: 6);
        });
}
```
{% endcode %}

Two methods set every rule at once, so that none of them can be changed in the backoffice:

* `CopyFrom` uses the global rules.
* `KeepNone` turns every rule off.

To use different values for some rules, set them after calling one of these methods.

{% hint style="info" %}
To read the settings of a Document Type in your own code, use `IOptionsFactory<ContentTypeVersionCleanupPolicySettings>`. `IOptionsMonitor` and `IOptionsSnapshot` cache the settings, so they can miss changes made in the backoffice.
{% endhint %}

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

## Upgrade from Umbraco 19

{% hint style="warning" %}
Cleanup is [enabled by default from Umbraco 20](https://github.com/umbraco/Umbraco-CMS/pull/25233). If your site doesn't set `EnableCleanup`, it starts permanently deleting old versions of documents and elements within about an hour of the upgrade. Deleted versions can only be restored from a database backup.

To keep cleanup off, set `EnableCleanup` to `false` before you upgrade. Sites that already set `EnableCleanup`, to either value, are not affected.
{% endhint %}

* Rules set on Document Types in the backoffice are moved to the new rules automatically.
* `KeepAllVersionsNewerThanDays` and `KeepLatestVersionPerDayForDays` still work, but are obsolete and will be removed in Umbraco 21. Replace them with `KeepWithin` and `KeepWithinDaily`. For example, `"KeepAllVersionsNewerThanDays": 7` becomes `"KeepWithin": "P7D"`. If both are set, the new setting is used.
* Days are kept per calendar day in UTC, and the current draft and published versions now count towards the rules.
