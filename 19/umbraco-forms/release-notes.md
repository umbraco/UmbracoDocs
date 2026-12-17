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

This section contains the release notes for Umbraco Forms 19 including all changes for this version.

### [19.0.1](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F19.0.1) (December 17th 2026)

* Installation: Wait until Umbraco is installed before populating the records index and the analytics data, so a new site no longer logs errors on its first start [#1822](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1822)
* Long Answer: Count a line break as one character when checking the maximum length, so text the browser accepted is no longer rejected on submit [#1849](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1849)
* Actions Menu: Group the actions on forms, folders and entries into sections, as the CMS does for content. A new **Data** group holds View Entries and View Analytics. Packages adding a Forms action can join it through the `FORMS_ENTITY_ACTION_GROUP_DATA` constant.

{% hint style="info" %}
In a forms collection, the button on each row runs the first action in the row's menu. For a form, that's now **View Entries**. On sites with Umbraco Deploy, it used to be **Add to Transfer Queue**.
{% endhint %}

### [19.0.0](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F19.0.0) (December 10th 2026)

Forms 19.0.0 is the first full release of Umbraco Forms 19. It needs Umbraco CMS `19.0.0` and .NET 11. This entry lists the changes since the first prerelease. For the new major version's changes, see the 19.0.0-rc1 entry below and the [Version Specific Upgrade Notes](upgrading/version-specific.md) article.

Sites that use Umbraco Deploy need Umbraco Forms Deploy `19.0.0`, released on December 10th 2026. For details, see the [Umbraco.Forms.Deploy](#umbraco.forms.deploy) section of this article.

{% hint style="warning" %}
Forms 19.0.0-rc1 doesn't run on Umbraco CMS `19.0.0-rc4` or later. If you tested the prerelease, upgrade Forms to 19.0.0 when you upgrade the CMS to 19.0.0.
{% endhint %}

#### Security

Forms 19.0.0 includes the fixes released in Forms 13.9.14, 17.7.2 and 18.3.2:

* Save a form submission as a new entry, so it can't overwrite an existing entry, unless editable form submissions are switched on [GHSA-phvp-fhpw-5hc4](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-phvp-fhpw-5hc4)
* Reject form submissions that aren't sent as form content, so they can't skip field validation and CAPTCHA checks [GHSA-r2vx-gp65-vx47](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-r2vx-gp65-vx47)
* Stop a form submission from changing the form's scripts and stylesheets, and use the default theme for an invalid theme name [GHSA-2p5c-6rmc-gwqw](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-2p5c-6rmc-gwqw)
* Multi-page Forms: Read only the fields of the page being submitted, and keep the validated values of earlier pages [GHSA-2p5c-6rmc-gwqw](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-2p5c-6rmc-gwqw)
* Enforce the **Manage Workflows** permission on the server, so users without it can't change a form's workflows or read their settings [GHSA-x276-j9r5-rmjw](https://github.com/umbraco/Umbraco.Forms.Issues/security/advisories/GHSA-x276-j9r5-rmjw)
* Entries: Retry only a workflow that is active and has already run for the entry

#### Workflow settings checked when a form is saved

Saving a form now refuses workflow settings that make the workflow fail on every submission. The workflow editor also checks the settings when you submit a workflow. If a setting is refused, the editor stays open and names the setting to change.

The new checks are:

* Email workflows: **Sender Email** must be an email address, or blank to use the address from your Umbraco configuration. A `[…]` placeholder, such as `[#senderEmail]`, is still accepted. A sender taken from the submission, such as `{email}`, is refused, because it lets a visitor choose the From address [#1825](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1825)
* Post to URL, Post as XML and Slack workflows: the URL must be a full `http://` or `https://` address. A URL containing a placeholder is still accepted, except for the Slack **Webhook URL** [#1830](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1830)
* Post as XML workflow: **Method** is now mandatory [#1830](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1830)

#### CSV export on CsvHelper 34

The CSV exports now use CsvHelper 34. The exported files don't change. Custom export types that inherit from `CsvExportTypeBase` need updating, and the `CsvExportDelimiter` setting is now checked at startup. For details, see the [CSV export on CsvHelper 34](upgrading/version-specific.md#csv-export-on-csvhelper-34) section of the Version Specific Upgrade Notes article.

#### Records index

* Reset and refill the records index once on each server after an upgrade from Forms 17 or 18. An index written by Forms 18 can't be searched by Forms 19, so it's rebuilt instead of kept
* Update the records index only once a record change is saved to the database
* Remove a field's values from the records index for existing entries when the field is made sensitive or deleted. Before, the values stayed until the index was rebuilt
* Leave sensitive field values out of the values `IRecordReaderService` returns

#### Other

* Form Design: Wrap long field captions and condition summaries in the **Design** view, and show each field's alias on its own line [#1815](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1815)
* Form Design: Keep a field's saved alias valid while it's unchanged. A form with an alias such as `æøå` can then still be edited [#1843](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1843)
* Form Design: Show the right setting values after you switch a field's type, and for a new prevalue source
* Form Templates: Read workflow settings from form exports made with Forms 14 or later, and load reject workflows [#1846](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1846)
* Themes: Don't block **Next** on a page that comes before a validation rule's fields [#1839](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1839)
* Themes: Focus an empty single or multiple choice field that fails validation [#1841](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1841)
* Entries: Show "This value is hidden." for sensitive values you don't have access to [#1848](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1848)
* Analytics: Let the column headings of the **Forms** table on the overview wrap, so the **Form** column keeps its width [Umbraco.Analytics.UI#53](https://github.com/umbraco/Umbraco.Analytics.UI/issues/53)
* Multi-page Forms: Stop a submission from hanging on SQLite when a later page has conditional fields [#1820](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1820)
* Workflows: Ignore empty entries in a Change Record State workflow's **Words**, so a trailing comma no longer matches every entry [#1830](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1830)
* Management API: Validate workflow settings with the same checks as form save, and name the refused settings in the error's `detail` [#1825](https://github.com/umbraco/Umbraco.Forms.Issues/issues/1825)
* Backoffice: Export the full public API from the Forms backoffice bundle, so Umbraco Forms Deploy's backoffice extensions load

{% hint style="warning" %}
This release changes some existing behaviour:

* Users without the **Manage Workflows** permission see the value of every workflow setting as `••••••••`, in the form designer and in form exports. When they save or import a form, its stored workflows are kept. A form they create gets the default workflows.
* Forms must be submitted as form content (`application/x-www-form-urlencoded` or `multipart/form-data`). Other requests to submit a form get a `400 Bad Request` response.
* A submission for an existing entry creates a new entry, unless [`AllowEditableFormSubmissions`](developer/configuration/README.md#alloweditableformsubmissions) is switched on.
* Saving a form now refuses some workflow settings. See [Workflow settings checked when a form is saved](upgrading/version-specific.md#workflow-settings-checked-when-a-form-is-saved).
{% endhint %}

### [19.0.0-rc1](https://github.com/umbraco/Umbraco.Forms.Issues/issues?q=is%3Aissue+label%3Arelease%2F19.0.0) (November 12th 2026)

{% hint style="warning" %}
This is a prerelease for testing. Don't use it on a production site.

Forms 19.0.0-rc1 needs Umbraco CMS `19.0.0-rc1`. It's published to NuGet and npm as a prerelease.

Sites that use Umbraco Deploy need Umbraco Forms Deploy `19.0.0-rc1`, released on November 13th 2026. For details, see the [Umbraco.Forms.Deploy](#umbraco.forms.deploy) section of this article.
{% endhint %}

#### Umbraco CMS 19 support

Forms 19 runs on Umbraco CMS 19 and .NET 11.

#### Breaking changes

Forms 19 removes code and front-end features that were announced for removal:

* Client-side validation with jQuery Validation, in favor of ASP.NET Client Validation ([announcement](https://github.com/umbraco/Announcements/issues/33))
* The Pikaday date picker, replaced by the browser's native date input ([announcement](https://github.com/umbraco/Announcements/issues/34))
* The `bootstrap3-horizontal` theme ([announcement](https://github.com/umbraco/Announcements/issues/35))
* Code marked as "Scheduled for removal in Umbraco Forms 19"

Forms also follows changes in Umbraco CMS 19:

* The records index uses the CMS search abstraction instead of Examine directly
* Settings that offer a single choice from a dropdown use `Umb.PropertyEditorUi.Dropdown.Single`
* The `@umbraco-forms/backoffice` types are generated from the CMS 19 OpenAPI document

The analytics screens now draw their charts and tables with the shared Umbraco Analytics UI package. The chart, table and date range elements in `@umbraco-forms/backoffice` are removed, and some analytics Management API parameters change.

For the details and upgrade steps, see the [Version Specific Upgrade Notes](upgrading/version-specific.md) article.

#### Other

* Delivery API: Return a validation error (422), instead of a 500 status code, for a file upload with invalid Base64 content
* Recycle Bin: Keep folders that hold a user's or user group's start folder when emptying the recycle bin, instead of failing. A message says how many were kept. For details, see the [Recycle Bin](editor/managing-forms/recycle-bin.md#folders-kept-because-they-hold-a-start-folder) article
* Recycle Bin: Hide the recycle bin from users with start folders
* Security: Show missing and trashed start folders in the start folder picker
* Security: Refuse a missing start folder when saving a user's or user group's Forms security, instead of saving part of the change

## Umbraco.Forms.Deploy

### 19.0.0 (December 10th 2026)

Forms Deploy 19.0.0 is the first full release of Umbraco Forms Deploy 19. It needs Umbraco CMS, Umbraco Forms and Umbraco Deploy `19.0.0`.

* Forms: Fix a stack overflow when restoring or transferring a Forms folder with all items below, if the folder has subfolders
* All items detailed under release candidates for 19.0.0.

### 19.0.0-rc1 (November 13th 2026)

{% hint style="warning" %}
Forms Deploy 19.0.0-rc1 needs Umbraco CMS, Umbraco Forms and Umbraco Deploy `19.0.0-rc1`.
{% endhint %}

#### Umbraco 19 support

Forms Deploy 19 runs on Umbraco CMS, Umbraco Forms and Umbraco Deploy 19, and .NET 11.

#### Permissions for deployed forms

A form that a deployment creates on the target environment now gets the Forms permissions configured there. The new `AllowFormSecurityDeploymentOperations` setting controls which permissions are applied:

* `FormsUserConfiguration` (default): the configured user group permissions, and the deploying user's own permissions. Deploy finds the deploying user on the target by email address, which needs the `ResolveUserInTargetEnvironment` setting.
* `FormsConfiguration`: the configured user group permissions only.
* `None`: no permissions.

User group permissions only apply when Forms manages security with user groups (`ManageSecurityWithUserGroups`). The permissions of forms that already exist on the target don't change. Permissions aren't transferred from the source environment.

For more information, see the [AllowFormSecurityDeploymentOperations](https://docs.umbraco.com/umbraco-deploy/getting-started/deploy-settings#allow-form-security-deployment-operations) section of the Deploy Settings article.

#### Other

* Forms: Update a form in the target's recycle bin instead of inserting it again. The form gets the changes and stays in the recycle bin
* Forms: Deploy the member mapping settings of form fields. Until now, deploying a form left these settings out. Forms that use member mapping show as changed once after upgrading
