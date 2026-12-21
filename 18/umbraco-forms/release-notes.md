---
description: >-
  Get an overview of the things changed and fixed in each version of Umbraco
  Forms.
---

# Release Notes

In this section, we have summarized the changes to Umbraco Forms released in each version. Each version is presented with a link to the [Forms issue tracker](https://github.com/umbraco/Umbraco.Forms.Issues/issues) showing a list of issues resolved in the release. We also link to the individual issues themselves from the detail.

If there are any breaking changes or other issues to be aware of when upgrading they are also noted here.

{% hint style="info" %}

If you are upgrading to a new major version, you can find information about the breaking changes in the [Version Specific Upgrade Notes](upgrading/version-specific.md) article.

{% endhint %}

## Release history

This section contains the release notes for Umbraco Forms 18 including all changes for this version.

### [18.4.0](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F18.4.0) (December 22nd 2026)

#### Workflow settings checked when a form is saved

Saving a form now refuses workflow settings that make the workflow fail on every submission. The workflow editor also checks the settings when you submit a workflow. If a setting is refused, the editor stays open and names the setting to change.

The new checks are:

* Email workflows: **Sender Email** must be an email address, or blank to use the address from your Umbraco configuration. A `[…]` placeholder, such as `[#senderEmail]`, is still accepted. A sender taken from the submission, such as `{email}`, is refused, because it lets a visitor choose the From address [#1825](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1825)
* Post to URL, Post as XML and Slack workflows: the URL must be a full `http://` or `https://` address. A URL containing a placeholder is still accepted, except for the Slack **Webhook URL** [#1830](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1830)
* Post as XML workflow: **Method** is now mandatory [#1830](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1830)

An existing Send email or Send XSLT email workflow with a sender taken from the submission, such as `{email}`, keeps sending. The next save of its form is refused until the sender is changed.

#### Other

* Entries: Encode the file name and location in an entry's file preview, and only link to `http` and `https` locations
* Installation: Wait for Umbraco to be installed before populating the analytics data, so the first start of a new site no longer logs errors [#1822](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1822)
* Long Answer: Count line breaks as one character when validating the maximum length, so text the browser accepted is no longer refused on submit [#1849](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1849)
* All items detailed under release candidates for 18.4.0.

{% hint style="warning" %}
This release changes some existing behaviour. Check the [Workflow settings checked when a form is saved](upgrading/version-specific.md#workflow-settings-checked-when-a-form-is-saved) section of the Version Specific Upgrade Notes article before upgrading.
{% endhint %}

### [18.4.0-rc](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F18.4.0) (December 10th 2026)

* Record Index: Remove a field's values from the records index for existing entries when the field is made sensitive or deleted. Before, the values stayed until the index was rebuilt. The form's records are re-indexed in the background. If the log reports that the re-index failed, rebuild the records index from the **Examine Management** dashboard
* Form Design: Wrap long field captions and condition summaries in the **Design** view, and show each field's alias on its own line [#1815](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1815)
* Workflows: Ignore empty entries in a Change Record State workflow's **Words**, so a trailing comma no longer matches every entry [#1830](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1830)
* Management API: Validate workflow settings with the same checks as form save, and name the refused settings in the error's `detail` [#1825](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1825)
* Multi-page Forms: Skip an advanced validation rule that uses a field on another page, so the rule no longer stops **Next** from working [#1839](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1839)
* Date Picker: Store a date typed into the field. Before, the entry was saved without a date unless one was picked from the calendar [#1840](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1840)
* Themes: Scroll to and focus a mandatory Single Choice or Multiple Choice field that is left empty when the form is submitted [#1841](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1841)
* Form Design: Save a form with a field alias containing `æ`, `ø` or `å`, as long as the alias is unchanged [#1843](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1843)
* Form Templates: Read the workflow settings of a template exported from Forms 14 or later. Before, creating a form from it failed [#1846](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1846)
* Form Templates: Add a template's **On Reject** workflows to the new form, instead of dropping them [#1846](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1846)
* Backoffice: Show the message from a notification handler that cancels a save, instead of only a cross on the **Save** button [#1847](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1847)
* Entries: Show **This value is hidden.** for a sensitive value withheld from the user, instead of `[isSensitiveValue]` [#1848](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1848)
* Entries: Leave withheld sensitive values out of the editable fields when editing an entry, so saving can't overwrite the stored value [#1848](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1848)
* Record Storage: On SQLite, stop submitting, approving, rejecting or deleting an entry from hanging and then failing with "database is locked" while workflows run. The operation now holds the database write lock until its workflows finish. A slow workflow, such as sending email or posting to a URL, delays other writes until then. SQL Server is unaffected [#1820](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1820)

### 18.3.2 (December 8th 2026)

* Save a form submission as a new entry unless editable form submissions are switched on, so a submission can't overwrite an existing entry [GHSA-phvp-fhpw-5hc4](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-phvp-fhpw-5hc4)
* Reject form submissions that aren't sent as form content, so they can't skip field validation and CAPTCHA checks [GHSA-r2vx-gp65-vx47](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-r2vx-gp65-vx47)
* Stop a form submission from changing the form's scripts and stylesheets, and use the default theme for an invalid theme name [GHSA-2p5c-6rmc-gwqw](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-2p5c-6rmc-gwqw)
* Multi-page Forms: Read only the fields of the page being submitted, and keep the validated values of earlier pages [GHSA-2p5c-6rmc-gwqw](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-2p5c-6rmc-gwqw)
* Enforce the **Manage Workflows** permission on the server, so users without it can't change a form's workflows or read their settings [GHSA-x276-j9r5-rmjw](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-x276-j9r5-rmjw)
* Entries: Retry only a workflow that is active and has already run for the entry

{% hint style="warning" %}
This release changes some existing behaviour:

* Users without the **Manage Workflows** permission see the value of every workflow setting as `••••••••`, in the form designer and in form exports. When they save or import a form, its stored workflows are kept. A form they create gets the default workflows.
* Forms must be submitted as form content (`application/x-www-form-urlencoded` or `multipart/form-data`). Other requests to submit a form get a `400 Bad Request` response.
* A submission for an existing entry creates a new entry, unless [`AllowEditableFormSubmissions`](developer/configuration/README.md#alloweditableformsubmissions) is switched on.
{% endhint %}

### [18.3.1](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F18.3.1) (November 19th 2026)

* Sidebar Navigation: Load every user in the Forms Security tree, instead of stopping at the first 100 [#1828](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1828)
* Provider Settings: Keep the stored value of a setting hidden by [`SettingsCustomization`](developer/configuration/README.md#settingscustomization) when its workflow or other provider is saved [#1829](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1829)
* Export: Show a custom export type's own name and description when it has no translation [#1833](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1833)
* Field Settings: Show the new type's setting values after switching a field's type [#1834](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1834)
* Prevalue Sources: Show the configured default values when creating a prevalue source [#1834](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1834)
* Workflows: Pass settings with a .NET type other than string, such as a toggle, to the Razor email template as text [#1836](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1836)

### [18.3.0](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F18.3.0) (November 12th 2026)

#### Consent details for the Data Consent field

The Data Consent field has a new optional **Consent details** setting. It holds formatted text shown under the checkbox, such as a link to your privacy policy. The **Accept Copy** setting is now labelled **Consent text**.

For more information, see the [Field Types](editor/creating-a-form/fieldtypes/README.md) article and discussion [#1508](https://github.com/umbraco/Umbraco.Forms.Issues/discussions/1508).

#### Content Security Policy nonce on Forms scripts

Forms now adds a nonce to the script tags it renders, including the reCAPTCHA v2 script. The scripts then run on a site with a nonce-based Content Security Policy (CSP).

External script and stylesheet URLs are now rendered as registered, without the Forms version.

For more information, see the [Content Security Policy nonce](developer/rendering-scripts.md#content-security-policy-nonce) section of the Rendering Forms Scripts article and discussion [#1554](https://github.com/umbraco/Umbraco.Forms.Issues/discussions/1554).

#### Recycle bin notifications

Moving a form or folder to the recycle bin, or restoring it, now publishes notifications that custom code can handle. There are eight: a cancelable notification before each operation and one after it, for forms and for folders.

Forms also refreshes its cache on all servers when a form or folder is moved to the recycle bin or restored.

For more information, see the [Recycle bin notifications](developer/extending/adding-an-event-handler.md#recycle-bin-notifications) section of the notification handler article and issue [#1803](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1803).

#### Other

* Multi-page Forms: Show the captions of prevalue answers given on earlier pages in workflow emails, instead of their stored values [#1821](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1821)
* Field Types: Show field type names and descriptions in the backoffice user's language [#1819](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1819)
* Date Picker: Update the moment library used by the date picker to 2.31.0 [GHSA-4p3w-j4w9-5jqw](https://github.com/advisories/GHSA-4p3w-j4w9-5jqw)
* All items detailed under release candidates for 18.3.0.

{% hint style="warning" %}
This release changes some existing behaviour. Check these sections of the Version Specific Upgrade Notes article before upgrading:

* [Forms Delivery API OpenAPI document](upgrading/version-specific.md#forms-delivery-api-openapi-document)
* [Data Consent field in custom themes](upgrading/version-specific.md#data-consent-field-in-custom-themes)
* [Placeholder values in HTML settings](upgrading/version-specific.md#placeholder-values-in-html-settings)
* [Content Security Policy nonce on Forms scripts](upgrading/version-specific.md#content-security-policy-nonce-on-forms-scripts)
{% endhint %}

### 18.3.0-rc2 (November 5th 2026)

The changes below are the ones made since `18.3.0-rc`. For everything else in this release, see the `18.3.0-rc` notes.

* Form Design: Show the **On Approve** and **On Reject** workflows in the workflow summary [#1814](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1814)
* Workflows: Keep the run order of a stage's workflows distinct after a workflow is moved to that stage from another one
* Data Retention: Fill in the configured default number of days, instead of 365, when a form stops retaining records forever [#1817](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1817)
* Recycle Bin: Keep folders that hold a user's or user group's start folder when emptying the recycle bin, instead of failing. A message says how many were kept. For details, see the [Recycle Bin](editor/managing-forms/recycle-bin.md#folders-kept-because-they-hold-a-start-folder) article
* Recycle Bin: Hide the recycle bin from users with start folders
* Security: Show missing and trashed start folders in the start folder picker
* Security: Refuse a missing start folder when saving a user's or user group's Forms security, instead of saving part of the change
* Security: Security fix for start folders
* Pickers: Clear a mandatory picker's validation error once a value is picked inside a block, so the block can be updated again. This covers the Form Picker (Single and Multiple), Theme Picker, Folder Picker and Form Details Picker, which now also block **Create** while empty [#1818](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1818)
* Theme Picker: Show a "Choose a theme" placeholder when no theme is picked, instead of looking as if the first theme was chosen
* Folder Picker: Keep the picked folders when a content property is saved. Values saved by earlier versions can't be recovered and now load as an empty selection
* Update dependencies to Umbraco CMS 18.3.0. The release candidate required 18.3.0-rc2 or later.

### [18.3.0-rc](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F18.3.0) (October 29th 2026)

* OpenAPI: Describe content routes in the Forms Delivery API document as the endpoints send them, so generated clients get the real properties
* Delivery API: Encode placeholder values inserted into an HTML submit message, as the Razor theme already does
* Form Templates: Apply the configured form defaults, such as data retention and the default stylesheet setting, to forms created from a template [#1817](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1817)
* Form Import: Keep a form's original creator and creation date when importing over an existing form
* Copy Form: Require a name for the copied form
* Copy Form: Treat a name for the copied form that contains only whitespace as empty, so the copy gets the usual generated name
* Recycle Bin: Return an error when restoring a form or folder that isn't in the recycle bin, instead of renaming it
* Forms Dashboard: Refresh the list of forms after a form is copied, moved, or moved to the recycle bin
* Themes: Encode the page captions and summary caption shown in the multi-page paging details
* Management API: Return a 404 status code, instead of a 500, when scaffolding a form from a template that doesn't exist

### 18.2.2 (October 27th 2026)
* Restrict the file types **Save as an XML file** can write and the templates **Send email with template (Razor)** can render [GHSA-6mm6-h9v6-mjmp](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-6mm6-h9v6-mjmp)
* Enforce form-level access and start folder checks on entries, entry exports, and form and folder operations [GHSA-56r2-v3fp-wj6h](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-56r2-v3fp-wj6h)
* Permissions: Show analytics and the forms list to users with the **View Entries** permission, and hide the actions they can't use [#1802](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1802)
* Upgrading: Fix a boot failure when upgrading to 18.2 if a form's creator or last editor has since been deleted
* OpenAPI: Fix the Forms Delivery API document failing when a discriminator mapping names a missing schema [#1805](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1805)
* Entries: Validate omitted mandatory fields when creating an entry through the Management API [#1806](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1806)
* Sidebar Navigation: Load users in pages, so installations with many users don't freeze when opening the Forms section [#1807](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1807)
* Entries: Show entries on first load when the default **All** state filter is selected [#1808](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1808)
* Submit Message: Treat an empty GUID as no **Go to page** on submit [#1801](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1801)
* Submit Message: Keep rich text formatting and line breaks in the submit message editor [#1804](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1804) [#1800](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1800)
* Workflows: Keep a form's workflows and submit message when the workflow settings open before the form has loaded [#1804](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1804)
* Field Settings: Move the group picker into the field's main settings [#1781](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1781)
* Copy Form: Keep references to other fields in field settings when copying a form [#1810](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1810)
* Date Picker: Keep the selected date when going back a page in a multi-page form, instead of swapping the day and month [#1811](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1811)

{% hint style="warning" %}
Entry exports are now stored for the user who generated them, and only that user can download them. Exports generated before the upgrade can no longer be downloaded, so generate them again. For details of the access checks, see the [Security](developer/security.md#access-to-forms-entries-and-exports) article.
{% endhint %}

### 18.2.1 (October 7th 2026)
* Migrations: Fix boot failure (`UFForms.Trashed`) when upgrading to 18.2.0 from an earlier release. See the [Version Specific Upgrade Notes](upgrading/version-specific.md) article for details

### [18.2.0](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F18.2.0) (October 6th 2026)

#### Form versions

A version of a form is now saved every time the form is saved, including its workflows. The Rollback action on a form lists the saved versions, shows what each one contains, and rolls the form back to the one you pick. A rollback is saved as a version of its own, so it can be undone the same way.

Pin a version to keep it. Pinned versions, and the most recent version of a form, are never removed.

Removing older versions is opt-in and set up in configuration. For the settings, see the [FormVersionCleanup](developer/configuration/README.md#formversioncleanup) section of the Configuration article.

For more information, see the [Rollback to a Previous Version](editor/managing-forms/rollback-to-a-previous-version.md) article.

#### Recycle bin

Deleting a form or a folder now moves it to a recycle bin, instead of removing it straight away. Deleting a folder moves everything inside it as well.

A form in the recycle bin no longer renders on your website, and the Forms API returns a "not found" response for it. Restore the form to bring it back, along with the folder it came from.

Nothing is removed from the database until you delete it from the bin. Deleting it there removes the form with its entries, workflows, stored versions, and user permissions.

As in the CMS, the recycle bin is only available to users without Forms start folders. A user limited to start folders can still move forms and folders to the bin, but an administrator restores, empties, or permanently deletes them.

For more information, see the [Recycle Bin](editor/managing-forms/recycle-bin.md) article.

#### Form history

The **Info** tab of a form now lists each change made to the form. An entry records when the form was created, saved, moved to the recycle bin, restored, rolled back, or deleted.

For more information, see the [Form History](editor/managing-forms/form-history.md) article.

{% hint style="info" %}
Form versions are kept indefinitely. Removing old versions is opt-in, so an upgrade never removes form history on its own.

To start removing them, set `Enabled` to `true` under `Umbraco:Forms:Options:FormVersionCleanup`, and set `KeepLatestVersions`, `KeepVersionsNewerThanDays`, or both. The most recent version of a form and any pinned version are always kept.
{% endhint %}

#### Other

* File Upload: Delete a form's uploaded files when the form is permanently deleted
* Folders: Don't permanently delete a folder that is, or contains, a start folder for a user or user group. The message names who to assign a different start folder to first
* All items detailed under release candidates for 18.2.0.

{% hint style="warning" %}
A folder that is, or contains, a start folder for a user or user group can't be permanently deleted. Give them a different start folder in the **Security** section first.
{% endhint %}

### 18.2.0-rc2 (October 2nd 2026)

The changes below are the ones made since `18.2.0-rc`. For everything else in this release, see the `18.2.0-rc` notes.

* Form Design: Warn when a form was changed by someone else since you opened it, instead of overwriting their changes on save
* Workflows: Reject a form save when a mandatory workflow setting is empty or contains only whitespace
* Workflows: Require the **Email Template** setting of the **Send email with template (Razor)** workflow [#1790](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1790)
* Rollback: Show the form's workflows in the version preview, and include them when comparing versions
* Rollback: Mask secret workflow settings in the version preview
* Form History: Record an entry when a form is created
* Delivery API: Return a 400 or 415 status code, instead of a 500, for entry submissions that can't be processed
* Themes: Fix conditions when the same form is rendered more than once on a page [#1799](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1799)
* Data Retention: Delete records scheduled for removal in batches, so a large backlog no longer fails to delete [#1796](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1796)
* Prevalue Sources: Read the options of the Umbraco Documents source from the published content cache, to speed up forms that use it [#1791](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1791)
* Notifications: Show the message from a notification handler that cancels a form save [#1785](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1785)
* Form Submission: Fix submitting a form on a page whose URL has a `model` query string parameter [#1793](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1793)
* Form Entries: Show a loading indicator while entries load [#1789](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1789)
* Field Design: Reject a field name or alias that contains only whitespace [#1788](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1788)
* Form Design: Show the invalid state for a form name that contains only whitespace
* Form Design: Open the field type picker directly when changing the answer type of a field [#1778](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1778)
* Form Design: Show condition summaries next to the page, group, or field they belong to [#1787](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1787)
* Form Design: Use the same drag handle and reorder icons as the CMS [#1792](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1792)

{% hint style="warning" %}
A form that already has an empty mandatory workflow setting can't be saved until that setting is filled in. The error message names the workflow. Loading the form isn't affected.

A Management API client can send the `concurrencyToken` returned by `GET /form/{id}` with `PUT /form/{id}`. If the form was saved since, the update is rejected with a 409 "Conflict" status code. A request without the token still overwrites the form, as before.
{% endhint %}

### [18.2.0-rc](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F18.2.0) (September 17th 2026)

* Records: Add create and delete endpoints to the Management API
* Field Types: Add a Decimal storage type for field values, so decimals keep their fractional part instead of being stored as whole numbers [#1515](https://github.com/umbraco/Umbraco.Forms.Issues/discussions/1515)
* Form Entries: Show a record's additional data in the entry details [#1602](https://github.com/umbraco/Umbraco.Forms.Issues/discussions/1602)
* Date Fields: Format date field values in the record's own culture in the entries grid, exports, and workflow output [#1773](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1773)
* Data Sources: Fix foreign key detection for SQL database data sources [#1768](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1768)
* Data Sources: Render the data source type settings on the initial workspace load [#1770](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1770)
* Providers: Handle unregistered provider types without failing the provider listings [#1769](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1769)
* Forms Dashboard: Fix incorrect pagination when searching forms [#1776](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1776)
* Delivery API: Resolve local links in the message shown on submit [#1227](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1227)
* Delivery API: Return rich text as JSON when `RichTextOutputAsJson` is enabled [#1779](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1779)
* File Upload: Fix the page reload when pressing Enter to add an allowed file type [#1780](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1780)
* File Upload: Fix the alignment and sizing of the allowed file type buttons [#1780](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1780)
* Field Previews: Fix the alignment of preview list items [#1635](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1635)
* Form Copy: Remap field ids in workflow conditions when copying a form [#1784](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1784)
* Permissions: Check the edit permission, not the view permission, before allowing an entry to be edited

{% hint style="warning" %}
The Post to URL, Post as XML, and Save as File workflows now send date field values in the ISO 8601 format.

For example, a date is sent as `2027-09-22T19:33:00`. These workflows previously used the format of whichever culture the server ran under. Update any integration that parses these values.

Date field values shown to people now follow the culture the entry was submitted with. The entries grid, the exports, the email and Slack workflows, and the Save as Umbraco Node workflow are affected.

For the full list of what changed and what to check, see the [Version Specific Upgrade Notes](upgrading/version-specific.md#date-formats-in-workflows-and-exports) article.
{% endhint %}

### 18.1.3 (September 24th 2026)
* Show form names as plain text in the **Move** and **Copy workflows** dialogs, so HTML in a name can't run as script [GHSA-r7qp-475g-rwpg](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-r7qp-475g-rwpg)
* Upgrading: Grant the Forms **Security** permission to the **Administrators** group without rolling back the upgrade. Sites stuck in the `Upgrading` state after installing 18.1.2 complete the upgrade on the next start.

### 18.1.2 (September 17th 2026)
* Require a dedicated user group permission for the Forms Security area, so that backoffice users cannot grant themselves Forms permissions [GHSA-8jv5-237g-mfj9](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-8jv5-237g-mfj9)
* Umbraco Licenses dependency updated to 18.0.3

{% hint style="warning" %}
Access to the Forms Security area now depends on a new **Security** permission. You grant it on the **Permissions** tab of a user group. The upgrade grants the permission to the built-in **Administrators** group only. Any other user group that manages Forms security must be granted the permission again by an administrator.
{% endhint %}

### [18.1.1](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F18.1.1) (August 27th 2026)

* Upgrading: Fix a boot failure when upgrading directly from Forms 17.5.0 [#1782](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1782)

{% hint style="warning" %}
If you run Forms 17.5.0, upgrade to 18.1.1 or later. Versions 18.0.0 to 18.1.0 do not recognize the migration state that Forms 17.5.0 ends on, and the upgrade fails at boot. For details, see the [Version Specific Upgrade Notes](upgrading/version-specific.md) article.
{% endhint %}

### [18.1.0](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F18.1.0) (August 20th 2026)

The changes below are the ones made since `18.1.0-rc`. For everything else in this release, see the `18.1.0-rc` notes.

* Prevent backoffice users without access to sensitive data from reading the values and uploaded files of fields marked as sensitive [GHSA-p6vj-8vxc-mf5c](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-p6vj-8vxc-mf5c)
* Withhold the details of the member who submitted an entry from backoffice users without access to sensitive data [GHSA-p6vj-8vxc-mf5c](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-p6vj-8vxc-mf5c)
* Upgrading: Fix a boot failure when upgrading directly from Forms 13.9.9 [#1772](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1772)
* API: Return problem details from the management API, so the real error message appears in the backoffice instead of `Unknown error`
* Localization: Sync the Czech, Danish, Spanish, French, Italian, Dutch, and Polish translation files with the current English keys
* Localization: Correct the Danish translations, including the term used for prevalue captions and the email-related labels
* Records: Read record field values in batches, instead of one database query per field value
* Records: Populate the Examine records index in groups of records, instead of holding every record for a form in memory at once

{% hint style="info" %}
This release changes who can download the files uploaded to a form that collects sensitive data. For details, see the [Sensitive Data](developer/security.md#what-sensitive-means-for-file-uploads) section of the Security article.

Upgrading rebuilds the Examine records index. Values captured before the upgrade are re-indexed without the data from fields marked as sensitive. This release also reduces how long that rebuild takes, especially on installations with many form entries.
{% endhint %}

### [18.1.0-rc](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F18.1.0) (August 6th 2026)

#### Member data

You can now connect form fields to member properties. A field mapped to a member property is pre-filled for the logged-in member, either as an editable field or a hidden one. Each member's form activity appears on a Forms tab in the Member editor. The analytics overview and per-form tables report the number of unique members who submitted a form.

For more information, see the [Connecting Fields to Member Data](editor/creating-a-form/connecting-fields-to-member-data.md), [Member Form Submissions](editor/member-form-submissions.md), and [Analytics](editor/analytics.md) articles.

#### Other

* Records: Store the submission page as a GUID (`UmbracoPageKey`), the preferred reference over the integer `UmbracoPageId` [#1719](https://github.com/umbraco/Umbraco.Forms.Issues/discussions/1719)
* Headless: Expose additional form settings in the Delivery API definition response [#1439](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1439)
* Record Export: Make the CSV export delimiter configurable [#1541](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1541)
* Workflows: Add `GetConfigurationErrors()` support for workflow types [#1709](https://github.com/umbraco/Umbraco.Forms.Issues/discussions/1709)
* Workflows: Populate the `Exception` property on `WorkflowExecutionFailedNotification` [#1700](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1700)
* Field & Workflow Settings: Add setting value converters so property editor UIs persist values correctly [#1569](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1569)
* Field & Workflow Settings: Support typed setting values (`int`, `decimal`, `enum`, `Guid`) [#1717](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1717)
* Email: Surface the underlying error detail when a Razor email view fails to render [#1571](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1571)
* Workflows: Persist additional data set during workflow execution [#1603](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1603)
* Workflows: Fix the workflow type label shown for a deleted workflow [#1713](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1713)
* Workflows: Fix `IFeatureCollection has been disposed` when running workflows via `RecordService` [#1362](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1362)
* Workflows: Resolve the rich text editor from the configured Data Type in the Send email (Razor) workflow [#1756](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1756)
* Email: Respect the `DefaultEmailTemplate` provided by an email template collection [#1737](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1737)
* Field Types: Fix the sensitive data toggle disappearing when enabled [#1415](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1415)
* Field & Workflow Settings: Keep the field editor open when settings validation fails
* Validation: Use the configured validation message for regular expression validation [#858](https://github.com/umbraco/Umbraco.Forms.Issues/issues/858)
* Form Design: Remove the top margin on the first form settings layout item [#1643](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1643)
* Form Permissions: Set the permissions for a new form from its creator, so copied and imported forms are set up correctly
* Delivery API: Return default field settings in the response when settings have not been edited [#1753](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1753)
* Data Sources: Fix the form wizard assigning a default prevalue source that hasn't been saved yet to foreign-key fields [#1751](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1751)
* Assets: Use the CMS cache buster so backoffice assets refresh after an upgrade [#1739](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1739)
* Upgrades: Migrate legacy XPath root node settings in prevalue sources and the Save as Umbraco node workflow to dynamic root
* Upgrades: Fix the prevalue source repair migration failing on SQL Server
* Analytics: Group charts by the viewer's local time zone instead of UTC, so they match the entries list [#1759](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1759)
* Workflows: Fix the Save as Umbraco node workflow parsing dates with the wrong culture, which could save the wrong date or fail the workflow [#1758](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1758)
* Workflows: Trim form names when parsing the `IgnoreWorkFlowsOnEdit` setting, so a comma-separated list of form names matches correctly
* Localization: Localize the delete confirmation dialog for pages, groups, fields, and workflows, and add German (de-de) [#1442](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1442)
* Backoffice Contexts: Normalize context-token alias strings to Forms + PascalCase [#1724](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1724)
* Field Types: Only lock the sensitive data toggle once its value has been saved, so it can still be turned back off before saving [#1762](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1762)

### 18.0.6 (August 18th 2026)
* Prevent backoffice users without access to sensitive data from reading the values and uploaded files of fields marked as sensitive [GHSA-p6vj-8vxc-mf5c](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-p6vj-8vxc-mf5c)
* Withhold the details of the member who submitted an entry from backoffice users without access to sensitive data [GHSA-p6vj-8vxc-mf5c](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-p6vj-8vxc-mf5c)

{% hint style="info" %}
This release changes who can download the files uploaded to a form that collects sensitive data. For details, see the [Sensitive Data](developer/security.md#what-sensitive-means-for-file-uploads) section of the Security article.

Upgrading rebuilds the Examine records index. Values captured before the upgrade are re-indexed without the data from fields marked as sensitive. On installations with many form entries, this rebuild can take some time to complete.
{% endhint %}

### [18.0.5](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F18.0.5) (July 22nd 2026)
* Enforce server-side validation of the form step to prevent bypassing page validation and CAPTCHA on submission [GHSA-fv48-47xr-hwfj](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-fv48-47xr-hwfj)

### [18.0.4](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F18.0.4) (July 13th 2026)
* Conditions: Apply page button conditions to the visible submit button [#1705](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1705)
* Conditions: Fall back to the option value when a choice caption is empty [#1727](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1727)
* Field Types: Guard against empty prevalue captions and values [#1386](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1386)
* Field Mapping: Align fields in the field mapping property editors [#1716](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1716)
* Form Entries: Truncate long field values in the entries collection table [#1708](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1708)
* Workflows: Record a failed workflow in the audit table so it can be retried [#1372](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1372)
* Workflows: Prevent unintended auto-approval when a workflow changes a record's state [#1598](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1598)

### [18.0.3](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F18.0.3) (July 2nd 2026)
* Fix upgrade failure when `DisableRecordIndexing` is set to `true`

### 18.0.2 (July 1st 2026)
* Analytics: Fix intermittent startup failure caused by the historical data backfill

### [18.0.1](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F18.0.1) (June 30th 2026)
* Added translations
* Form Design: Fix field layout overflow in multi-column fieldsets [#1682](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1682)
* Magic Strings: Resolve to field alias when captions collide [#1735](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1735)
* Field Types: Make `text-with-field-picker` editor controls full width [#1740](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1740)
* Workflows: Persist selected order when reordering workflow stages [#1741](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1741)
* Form Entries: Fix infinite error loop on entry details after browser back [#1742](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1742)

### 18.0.0 (June 25th 2026)
* Update dependencies to 18.0.0
* All items detailed under release candidates for 18.0.0.

### 18.0.0-rc2 (June 18th 2026)

* Update dependencies to 18.0.0-rc2

### 18.0.0-rc1 (June 4th 2026)

* Update dependencies to 18.0.0-rc1

## Umbraco.Forms.Deploy

### 18.1.0 (November 27th 2026)

* Forms: Fix a stack overflow when restoring or transferring a Forms folder with all items below, if the folder has subfolders
* All items detailed under release candidates for 18.1.0.

### 18.1.0-rc1 (November 13th 2026)

#### Permissions for deployed forms

A form that a deployment creates on the target environment now gets the Forms permissions configured there. The new `AllowFormSecurityDeploymentOperations` setting controls which permissions are applied:

* `FormsUserConfiguration` (default): the configured user group permissions, and the deploying user's own permissions. Deploy finds the deploying user on the target by email address, which needs the `ResolveUserInTargetEnvironment` setting.
* `FormsConfiguration`: the configured user group permissions only.
* `None`: no permissions.

User group permissions only apply when Forms manages security with user groups (`ManageSecurityWithUserGroups`). The permissions of forms that already exist on the target don't change. Permissions aren't transferred from the source environment.

The setting needs Umbraco Forms 18.1.0 or later. With an earlier version, Forms applies permissions to new forms itself, as before. Any value other than the default then makes the deployment of a new form fail.

For more information, see the [AllowFormSecurityDeploymentOperations](https://docs.umbraco.com/umbraco-deploy/getting-started/deploy-settings#allow-form-security-deployment-operations) section of the Deploy Settings article.

#### Other

* Forms: Update a form in the target's recycle bin (Umbraco Forms 18.2.0 or later) instead of inserting it again. The form gets the changes and stays in the recycle bin
* Forms: Deploy the member mapping settings of form fields (Umbraco Forms 18.1.0 or later). Until now, deploying a form left these settings out. Forms that use member mapping show as changed once after upgrading

### 18.0.1 (July 24th 2026)

* Fix Umbraco Forms artifact property mappings lost on transfer/restore, including *Show summary page* and related form settings [#331](https://github.com/umbraco/Umbraco.Deploy.Issues/issues/331)
* Fix deploy of `Form.MessageOnSubmitBlocks` and its block element type dependencies (Umbraco Forms 17.3.0 or later)

### 18.0.0 (June 25th 2026)

* Compatibility with Umbraco Forms 18 and Deploy 18

## Legacy release notes

You can find the release notes for versions out of support in the [Legacy documentation on GitHub](https://github.com/umbraco/UmbracoDocs/blob/umbraco-eol-versions/12/umbraco-forms/release-notes.md) and [Umbraco Forms Package page](https://our.umbraco.com/packages/developer-tools/umbraco-forms/).
