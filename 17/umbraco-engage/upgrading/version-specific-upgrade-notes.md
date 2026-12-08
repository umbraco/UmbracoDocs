---
description: >-
  Version-specific documentation for upgrading to new major versions of Umbraco
  Engage.
---

# Version specific Upgrade Notes

This article provides specific upgrade instructions and breaking changes introduced when migrating from major version 13 of Umbraco Engage to version 17.

{% hint style="info" %}
When upgrading to a new minor or patch version, learn about the changes in the [Release Notes](../release-notes.md) article.
{% endhint %}

## Breaking changes

### 17.6.0 (Reporting data generation time)

Engage 17.6.0 changes how Engage schedules reporting data generation:

* Engage reads an explicit `DataGenerationTime` in the reporting time zone. Engage versions before 17.6.0 used the time zone of the web server. If you set both `Timezone` and `DataGenerationTime`, generation can run at a different time after you upgrade.
* An empty or invalid `DataGenerationTime` no longer turns generation off. It now means Engage chooses the time. To turn generation off, set `DataGenerationEnabled` to `false`.

For details, see [Reporting](../developers/settings/configuration.md#reporting).

### 17.6.0 — Consent and the original referrer

#### Call `consentGranted()` after a visitor grants consent

If your site reloads the page after a visitor grants analytics consent, replace that reload with a call to `umbracoEngage.analytics.consentGranted()`. A reload replaces the original referrer with the site's own URL, so the visit is recorded without its real source.

`consentGranted()` stores the original referrer in a short-lived `ue-consent-referrer` cookie and then reloads the page. Engage reads the referrer from the cookie, and removes it. The cookie is only written for visitors who grant consent. Pass `{ reload: false }` to store the referrer and handle the navigation yourself.

Sites that do not reload the page after consent are not affected.

See [How to become GDPR compliant using Cookiebot](../security-and-privacy/gdpr/how-to-become-gdpr-compliant-using-cookiebot.md) for how to call it from a consent callback.

### 17.2.0 — Database Schema Alignment

Engage 17.2.0 introduces a rewritten analytics data cleanup system and a database schema alignment. This is a **manual post-upgrade step** that requires running SQL scripts during a maintenance window.

See the [Schema Alignment Guide](schema-alignment-guide.md) for full details on the cleanup changes, configuration settings, and step-by-step post-upgrade instructions.

### 17.0.0 (Umbraco Engage v17 Launch)

With the introduction of Engage version 17, breaking changes have been introduced to accommodate the transition between multiple major versions of the core CMS.

#### Database Changes

Three database structure changes have been introduced in the transition from Engage v16 to v17. The first is the migration to userKeys instead of userIds. All references to Umbraco users in Engage tables have now been updated to use the unique key of that user instead.

The same applies to all references to Umbraco user groups in Engage tables. They have also been updated to use the unique key of that user group instead.

The last update involves a change to the `[umbracoEngageAbTestingAbTestVariant]` table, which now contains a new column `[redirectNodeKey]` , which contains a NodeKey used for Split URL A/B Tests.

#### Regenerate Reporting Data

After upgrading to Engage v17 from an older major version, you need to manually regenerate the reporting data to ensure Analytics works correctly.

To regenerate the reporting data:

1. Go to the **Settings** section in the Umbraco backoffice.
2. Navigate to **Engage** > **Configuration**.
3. Select the **Reporting** tab.
4. Click the **Regenerate** button.

{% hint style="warning" %}
Until the reporting data is regenerated, Analytics dashboards may show incomplete or missing data.
{% endhint %}

#### Public Services

Engage v17 introduces new overloads of public-facing service methods to allow the use of keys where previously numeric IDs were expected, resolving [issue #23](https://github.com/umbraco/Umbraco.Engage.Issues/issues/23). These overloads have been added to the following services:

* IAbTestingVisitorService
* IGoalService
* IPersonaService
* ICustomerJourneyService

This means that these services work without the use of magic numbers that are environment-dependent, and instead allow for the use of a key that is shared between environments. This also marks the introduction of the [Deploy](../add-ons/deploy.md) add-on (`Umbraco.Engage.Deploy`) for Engage v17. It allows for the transferring of goals, personas, customer journeys, and A/B tests, adding even more use cases to these service changes.

#### Nullability

Engage v17 enables strict nullable reference types across all projects. This may cause compilation warnings/errors if you're extending or implementing Engage interfaces.&#x20;
