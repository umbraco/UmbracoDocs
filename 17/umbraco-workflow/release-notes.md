---
description: Get an overview of the changes and fixes in each version of Umbraco Workflow.
---

# Release notes

In this section, we have summarized the changes to Umbraco Workflow that were released in each version. Each version is presented with a link to the [Workflow issue tracker](https://github.com/umbraco/Umbraco.Workflow.Issues/issues) showing a list of issues resolved in the release. We also link to the individual issues themselves from the details.

If there are any breaking changes or other issues to be aware of when upgrading, they are also noted here.

{% hint style="info" %}
Check the [Version Specific Upgrade Notes](upgrading/version-specific.md) article for breaking changes when upgrading to a new major version.
{% endhint %}

## Release History

This section contains the release notes for Umbraco Workflow 17, including all changes for this version.

### [17.6.3](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.6.3) (December 16 2026)

{% hint style="warning" %}
This version includes a migration that deletes duplicate content review records. Back up the database before upgrading.
{% endhint %}

#### Content review fixes

* Fixes pages being listed more than once in **Workflow** > **Content reviews** and in the content review export. The Content reviews settings screen added a copy of each new review every time **Save** was clicked. Reviews on invariant documents were also stored under the default language, where the document editor did not find them again [#196](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/196).
* Adds a migration that removes the duplicate content review records already stored. For each page and language, the most recent configuration is kept. Where a page has more than one due date and has never been reviewed, the earliest due date is kept.
* Content review groups are now inherited in the same way as content approval groups. A document uses the group set for its own language. When none is set, it uses the group set for the default language. This applies to the content type and to each ancestor in turn.
* Fixes invariant documents not inheriting a review group from an ancestor that varies by culture. These documents showed no inherited group in the **Content reviews** box and were missing from the reviewer's **Stale content** list.
* Fixes the **Stale content** list missing a reviewer's documents when more than 100 reviews assigned to other groups were due earlier.

{% hint style="info" %}

A document in a non-default language, with no review group set for that language, now inherits the review group set for the default language. These documents can start to appear in the **Stale content** list and in reminder emails for that group.

{% endhint %}

#### Performance improvements

* Improves Backoffice performance on sites with many active workflows or many content reviews. The pending approval and pending review flags no longer query the database for every document tree, item, and search response.
* The content review lists read only the requested page of results. Previously, every review that was due was read in full to show one page.
* Adds a database index to the content review table. The index is added by a migration when upgrading.
* A pending review flag can take up to one minute to appear after a review becomes due.
* The `IInstancesRepository`, `IContentReviewNodeRepository`, and `IContentReviewConfigRepository` interfaces have new methods. Each has a default implementation, so custom implementations do not need to change.

#### Other bug fixes

* Fixes notification emails sent to an approval group's email address showing raw keys, such as `[summary]`, in the summary. This happened when the group had no group language set. The email now uses the default language [#206](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/206).

### [17.6.2](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.6.2) (December 10 2026)

* Fixes the external approval page showing a "Page Not Found" message in the content preview on headless sites. The new `ExternalApprovalPreviewUrlProviderAlias` setting selects a URL provider, and the approval page shows the external preview URL from that provider. Refer to the [External Approval](getting-started/external-approval.md#content-preview) article for details [#204](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/204).
* Fixes **View differences**, the segment selector, and the preview environments menu failing on the external approval page. These features required a Backoffice login, which a reviewer using the approval link does not have.
* The segment selector on the external approval page lists only the segments the content has values for. The preview environments menu shows the selected environment in the approval page instead of opening a new tab.
* The constructor of `ExternalApprovalController` has changed. The previous constructor is obsolete and is removed in Workflow 19. The `Complete` action has moved to the new `CompleteExternalApprovalController`, with no change to the URL.
* Fixes the comment field in the approval request dialog not letting the last character be deleted [#205](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/205).
* The approval request dialog no longer shows a validation message on a mandatory field before the field has been edited. The submit button is disabled while a mandatory field is empty.
* Fixes the approval request dialog not opening for Release Sets. The submit button in the dialog for a Release Set is labeled **Request approval**.
* Fixes the items and tasks in a Release Set not showing on Umbraco CMS 17.8 and later.
* While a Release Set is in a workflow, the Release Set workspace shows the **Workflow detail** button and hides **Save** and **Save and publish**. The preview, differences, and attachment actions are not shown in the workflow detail for a Release Set, as they do not apply to Release Sets.
* A new Release Set can't be saved until it has a name. **Save and publish** is hidden until the Release Set has been saved.
* Workflow lists show the name of the Release Set for a Release Set workflow, and link to the Release Set instead of the document workspace.

### [17.6.1](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.6.1) (November 30 2026)

* Rejecting a change opened the "assign to" dialog missing the author's name. The dialog also opened when there was no earlier approval stage to choose from, such as in a single-stage workflow, where a reject should go straight back to the author. Both came from the reject action never learning which task was current, due to the Workflow manager context not resolving [#200](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/200).
* Approving the last stage of a workflow briefly showed the no-permission alert in place of the action buttons, as the modal closed. The actions panel no longer modifies its content if there is no active task, so the modal closes without the message appearing [#201](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/201).

### [17.6.0](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.6.0) (November 17 2026)

* Fixes the scheduled date, status, and type text in workflow emails showing a raw localization key, such as `[scheduledforat]`. The key appeared when the recipient's culture had no translation. The text now falls back to the default culture [#197](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/197).
* Fixes a request that sets only an **Unpublish on** date being labeled as a scheduled publish in the workflow detail panel and the workflow history. The label now describes an unpublish. When both dates are set, the request is still described as a scheduled publish [#198](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/198).
* Resolves security advisory [GHSA-vw5g-jmgg-hw78](https://github.com/umbraco/Umbraco.Workflow.Issues/security/advisories/GHSA-vw5g-jmgg-hw78).
* Resolves security advisory [GHSA-7457-w8c8-jh29](https://github.com/umbraco/Umbraco.Workflow.Issues/security/advisories/GHSA-7457-w8c8-jh29).

### [17.6.0-rc1](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.6.0-rc1) (October 29 2026)

#### Adds Excel export of workflow history

The workflow history and active workflows views now export to Excel (`.xlsx`) instead of CSV. The workbook contains two sheets:

* **Workflows** - one row per workflow task.
* **Property Changes** - one row per changed property, culture, and segment, linked to the Workflows sheet by workflow key.

The existing CSV export endpoint is unchanged.

#### Email dates shown in the recipient's time zone

Dates in workflow emails, including scheduled publish dates and content review due dates, are now shown in the recipient's time zone. The time zone is stored when the user signs in to the backoffice. When no time zone has been stored for a recipient, the server time zone is used [#189](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/189).

{% hint style="warning" %}
Email templates that have been customized are not updated automatically. To show dates in the recipient's time zone, update the customized templates to format dates with `Model.FormatDateTime(date, format, culture)` or `Model.FormatDate(date, format, culture)`, instead of calling `ToString` on the date. The `ApprovalRequest` template also passes `Model.ScheduledDate` as an extra argument to `emailApprovalRequestIntro`. Compare your copies with the templates shipped in `Umbraco.Workflow.StaticAssets/Views/Partials/workflow/email`.
{% endhint %}

#### Bug fixes and other changes

* Fixes customized email templates in `Views/Partials/workflow/email` being ignored when running in `BackOffice` development mode.
* Renders the template shipped with Workflow when a customized copy on disk fails to compile, instead of failing to send the email. The compilation error is logged.
* Extends the Email Templates health check to report customized templates that fail to compile.
* Fixes content-type approval configuration for one culture being applied to all other cultures. The configuration now resolves for the requested culture, falling back to the default culture.

### [17.5.4](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.5.4) (October 13 2026)

#### Adds separate Request publish and Request unpublish actions

The **Request approval** button in the document workspace is now labeled **Request publish**. When **Use workflow for unpublish** is enabled, a **Request unpublish** option is available from the button's menu [#185](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/185).

The request dialog no longer includes the **Action** option. The dialog headline shows the requested action and the document name. The **Publish on** date is hidden for unpublish requests.

Other changes to the request actions:

* Adds an **Unpublish** option to the **Request publish** menu for users who can't access the CMS **Save and publish** button. The option is shown when **Use workflow for unpublish** is disabled.
* Requesting an unpublish requires the publish permission when **Require publish for initiate** is enabled. This matches the rule for requesting a publish.
* Fixes the document workspace **Unpublish** action ignoring Workflow's visibility rules when **Use workflow for unpublish** is enabled.
* Hides **Request publish** for documents in the recycle bin.
* Preselects the current variant in the request dialog, and marks variants that are already in a workflow.

#### Bug fixes and other changes

* Fixes documents without a default language variant being unable to be sent for approval. A variant now only needs to exist to be submitted, matching the CMS publish rules. When only one variant can be submitted, it is preselected [#194](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/194)
* Allows the author or a Workflow administrator to cancel an approved workflow while its scheduled publish is pending. Cancelling the workflow clears the scheduled release [#188](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/188)
* Hides the document **Rollback** action while Workflow locks the document. This prevents publishing a version that hasn't been approved [#187](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/187)
* Fixes the empty scheduling section in the approval history details. The warning for a scheduled date that has already passed is now shown as well [#190](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/190)
* Reloads the document after a workflow is started, actioned, or unlocked. The reload is skipped when the document has unsaved changes.

### [17.5.3](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.5.3) (October 9 2026)

* Fixes approval group configuration failing under cultures that use a non-ASCII minus sign, such as Swedish [#186](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/186)

### [17.5.2](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.5.2) (September 30 2026)

* Ensures entity bulk actions are included in Workflow's action-visibility condition [#184](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/184)

### [17.5.1](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.5.1) (September 29 2026)

* Tightens `lock-active-content` setting. When active, content will now be locked at submit, rather than after the first approval. This ensures the comment added at submit always aligns with the content being approved [#180](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/180)
* Normalizes approval group languages when migrating from v13 [#181](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/181)
* Fixes broken collection layout in latest Firefox [#182](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/182)
* Decouples Workflow administrators from the CMS Administrator user group. Workflow administrators can now be assigned from the Workflow settings. A migration populates this setting with the membership of the CMS Administrators group [#183](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/183)

### 17.5.0 (September 24 2026)

{% hint style="warning" %}
Umbraco Workflow 17.5.0 requires Umbraco CMS 17.7.0 or later.
{% endhint %}

The changes below are in addition to those in the release candidates. For everything else in this release, see the `17.5.0-rc` notes.

#### Adds the Content Calendar dashboard

A Content Calendar dashboard is now available in the Content section. It shows scheduled content, Release Sets, and Release Set items by month or week, with links through to each Release Set.

Access is controlled by the new **Read Content Calendar** user permission, which must be granted to user groups that need the dashboard.

#### Bug fixes and other changes

* Fixes items and tasks being left behind when a Release Set is deleted
* Fixes documents that vary by segment only being treated as culture-variant when initiating a workflow
* Returns an accurate error when no workflow is initiated because every requested culture already has an active workflow. Error notifications now show the server's message.
* Fixes the "Unable to initiate workflow" notification showing an empty variant list for invariant content
* Updates MailKit to 4.17.0

### 17.5.0-rc4 (September 18 2026)

* Fixes the document Publish and Unpublish entity actions skipping Workflow's visibility rules, which could make them available to users who should request approval instead

### 17.5.0-rc3 (September 11 2026)

* Replaces the `humanize` dependency with the backoffice's native duration localization in the workflow activity chart

### 17.5.0-rc2 (September 10 2026)

* Fixes inherited approval group members falling out of sync when a CMS user is saved or a user group is deleted
* Fixes several Advanced Search issues [#168](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/168):
  * Toggle (boolean) properties and other config-driven editors not receiving their data type configuration
  * Searches by data type or property editor ignoring properties excluded from the search
  * Searches built only from filters returning an error instead of results
  * Block List and Block Grid properties now search their raw value through a text input
  * Results now use a stable, relevance-based order
* Adds pagination to the Advanced Search results table

### [17.5.0-rc1](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.5.0-rc1) (September 7 2026)

* Fixes "View differences" on a workflow task returning an unhelpful error instead of a licensing message when Workflow is unlicensed [#176](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/176)
* Restructures the backoffice frontend build into per-feature packages:
  * Fixes asset caching not invalidating after an upgrade [#172](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/172) 
  * Fixes Workflow tab intermittently failing to render [#175](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/175)
* Fixes group approval emails missing content when the group has no language set [#173](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/173)
* Fixes several Advanced Search issues [#168](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/168): 
  * Empty value inputs for config-driven property editors
  * Invariant properties incorrectly treated as empty when cultures are selected
  * ContentPicker/MultiNodeTreePicker searches returning unrelated results
* Adds a "Clear selection" action and a loading indicator to the Advanced Search dashboard [#168](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/168)
* Fixes due-date save and permission gaps in document-editor content reviews
* Enforces mandatory workflow comments server-side on approve/reject, closing a gap in the external approval and email reply channels

### 17.4.2 (August 31 2026)

* Fixes culture resolution for external approval using an invariant workflow on a culture-variant document.
* Further improvements to segment display in the change description element.

### [17.4.1](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.4.1)  (August 25 2026)

* Fixes a bug where segments associated with a workflow process could be truncated [#170](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/170)
* Fixes a 13-to-17 migration bug incorrectly referencing the `WorkflowUserGroups` table [#169](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/169)
* Improves display of segments associated with a workflow process, handling documents with multiple segments. Segments are now mapped to their name, rather than displaying the alias only.

### [17.4.0](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.4.0)  (August 20 2026)

#### Adds approval by magic link and email reply

Reviewers can now approve or reject a workflow task directly from the notification email. 

Tasks can be approved in two ways:
* By opening a secure, time-limited link without logging in to the backoffice
* By replying to the email with an approve or reject instruction

New health checks validate the action-by-email and external approval configuration.

This feature requires a license. Check the [External Approval](getting-started/external-approval.md) article for more information.

#### Adds Date mode for content reviews

Content review due dates can be set to a specific date instead of only a recurring period. When editing an existing configuration, the due date can be regenerated from the current date or from the content's last published date.

#### Workflow actions moved to extensions

Approve, reject, cancel, and resubmit actions, along with the preview, diff, and attachment buttons, are now implemented as extensions. This lays the groundwork for third-party actions to be registered alongside the built-in ones.

#### Bug fixes and other changes

* Fixes a SQL syntax error when loading approval groups under cultures whose negative sign is not the ASCII hyphen, such as `sv-SE` [#165](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/165)
* Fixes errors when opening Settings > Workflow > Content approvals > Configuration on an unlicensed install, including a settings tree node incorrectly labeled `workflow_workflow` [#164](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/164)
* Fixes advanced search so toggle properties can be searched and read-only label properties correctly show a search input [#163](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/163)
* Fixes a bug where licensed settings values were reset to their defaults when saved from an unlicensed install
* Fixes tooltip positioning in the Advanced Search dashboard
* Fixes the reject dialog showing a "reject to group" option when rejecting at the first stage of a workflow
* Fixes the workflow modal breaking when SignalR triggers a rebuild of its host element
* Adds health checks for email notification configuration, action-by-email configuration, email template integrity, and external approval configuration
* Localizes email templates at render time instead of maintaining a separate template per culture
* Normalizes stored content review culture values for invariant content
* Fixes orphaned data rows left behind when deleting an alternate version

### 17.3.6 (July 24 2026)

* Fixes a bug where teardown of a required context was not correctly guarded in a specific code path, leaving Workflow unresponsive.

### [17.3.5](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.3.5) (July 17 2026)

* Ensures approval group language is unwrapped from JSON array when sending notifications to a group email [#162](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/162)

### [17.3.4](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.3.4) (July 9 2026)

#### Improvements to reminder email notifications
* Emails correctly follow rejection target in rejected workflows [#154](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/154)
* Reminders skip recycled content
* Hardens cancel-on-delete paths that were potentially leaving active workflows after content deletion

### Extends permissions for initiating approval workflows
* Fallback permissions are considered when setting action state
* Adds optional setting to require publish permission, or default to requiring update permission (legacy behaviour)

### Bug fixes and other changes

* Fixes a bug where the workspace view never loaded for segmented culture-invariant documents [#159](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/159)
* Fixes a bug where Document Type content review configuration was not properly persisted [#158](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/158)
* Fixes a bug where the `Lock active content` setting was not correctly applied [#161](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/161)

### [17.3.3](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.3.3) (June 17 2026)

#### Approval configuration decoupled from settings

New-node approval flow and exclude-nodes configuration have been moved out of the settings save flow. Each configuration type now has its own dedicated API endpoints, repositories, and self-sufficient UI components. This completes the separation of all approval configuration from the global settings object.

Workflow configuration on a content node is now readonly when the node has an active workflow. This prevents changes to configuration while a workflow is in progress.

#### Bug fixes and other changes

* Fixes a bug where orphaned task approvals left over from an earlier migration could cause errors when querying workflow tasks. A new migration cleans up orphaned approval records, and the task query now guards against invalid approvals. [#147](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/147)
* Fixes a bug where incorrectly created permissions columns were added to the database during the 17.3.1 migration. A new migration removes the obsolete columns. [#154](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/154)
* Fixes a bug where a workflow task could show as pending for a user who had already approved, when the approval threshold was greater than one.
* Fixes a bug where the request-approval action was not visible on new (unsaved) content nodes due to missing state in the visibility condition. [#148](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/148), [#153](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/153)
* Fixes a race condition in the workflow context initialization that could cause approval group configuration to resolve before context data was available.
* Broadens the content type selection for content reviews, allowing more Document Types to be eligible for review configuration. [#155](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/155)

### [17.3.2](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.3.2) (June 4 2026)

#### Document Type approval configuration decoupled from settings

Document Type approval flow configuration has been decoupled from the workflow settings save flow. The configuration component is now self-sufficient, fetching and saving its own data via a dedicated repository and API endpoints. This means:

* Document Type approval flows are managed independently, without saving the entire settings object.
* New API endpoints for reading, updating, and deleting Document Type configuration (`GET`, `PUT`, `DELETE`).
* Document Type approval flows can also be managed directly from the approval group roles view, opening a dedicated modal for the selected group's Document Type assignments.
* A Document Type picker is used to select the type before the flow modal opens, replacing the previous inline type selector.

#### Conditional frontend package registration

Licensed feature modules (Content Reviews, Release Sets, Alternate Versions, Content Calendar) are now registered conditionally based on the license state. Previously all packages were registered eagerly regardless of license. Unlicensed features are no longer loaded into the extension registry, reducing unnecessary client-side overhead for unlicensed installations.

#### Bug fixes and other changes

* Fixes a bug where the content type ID was incorrectly accessed when generating email notifications, which could cause emails to fail or reference the wrong content type [#149](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/149)
* Fixes a bug where variant-specific Document Type approval configuration was not displaying correctly when switching cultures.
* Fixes a bug where submitting content for approval did not first validate the document, potentially allowing invalid content to enter a workflow.
* Fixes a bug in the request-approval visibility condition where the button could appear or disappear incorrectly due to race conditions in context observation.
* Adds UTC annotation in email date translations. This is a partial fix for [#149](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/149) while we investigate persisting user locales to allow localizing datetime values in emails.
* Adds validate and save before submitting for approval. This change will eliminate cases where a workflow process fails to publish due to invalid content, as the content is validated before submission. This is feature-parity with Workflow 13.

### [17.3.1](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.3.1) (May 22 2026)
 * Fixes lingering bugs related to approval group role display [#145](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/145)
 * Improvements to invariant permission handling and display.
 * Embeds implementations (avoiding lazy-loading) in the core package to generated fewer chunks. This in turn reduces the number of files downloaded when the Backoffice loads.

### [17.3.0](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.3.0) (May 14 2026)

* Adds support for additional preview environments via custom URL providers [#130](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/130)
* Adds CSV exports for content approval and content review activity 
* Adds a UI property for enabling/disabling Alternate Versions
* Adds cross-cutting cache management between Group and Permission repositories
* Restores `View differences` button in workflow detail overlay [#139](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/139)
* Fixes a bug where scheduled workflows were treated as UTC, but not generated as such. This change also updates Workflow's date pickers to use Umbraco's `DateTimeWithTimeZonePicker` editor [#138](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/138)
* Fixes a bug where the node name was not always shown in the request-approval dialog [#140](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/140)
* Improves interactivity in variant picker, increasing the click target to the entire ref-node element [#142](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/142)
* Fixes a bug where excluded nodes were not falling back to the user's default workspace actions [#143](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/143)
* Fixes a bug related to NPoco's handling of multiple properties decorated with `[Reference]` attribute in a FetchOneToMany query [#145](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/145) 
* Fixes a migration bug where int-to-guid mapping dictionary may throw with a key collision [#144](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/144)
* Fixes a potential foreign key constraint violation when assigning permissions in a migration
* General improvements in @umbraco-workflow/backoffice NPM package

### [17.2.0](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.2.0) (April 16 2026)

* All changes from 17.2.0 release candidates
* Replaced RazorLight with IRazorViewEngine and precompiled Razor views shipped in the StaticAssets library. Email templates are now standard partial views, making customization simpler and removing the third-party RazorLight dependency. [#129](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/129)
* Fixed email reminder period not being read from settings.
* Added option to create an empty alternate version instead of always cloning the current content.

### [17.2.0-rc](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.2.0-rc) (March 20 2026)

#### Content review configuration from the document workspace 

Content review settings can now be managed directly from the document workspace, without navigating to the dedicated Content Reviews settings area. When editing a content node, a new config panel shows the assigned review group, review period, and whether the configuration is explicit or inherited.

Editors can add, edit, or remove review configuration in-place, with changes taking effect immediately. Removing an explicit configuration causes the node to fall back to inherited settings from ancestor nodes or Document Type config.

#### Performance: cached approval groups and permissions

Approval group and permission data is now cached in memory using a decorator pattern over the existing repositories. These hot-paths in Workflow are read on every workflow initiation, task progression, dashboard load, and content tree decoration. 

The cache uses a ConcurrentDictionary for thread safety and prefix-based selective invalidation. A mutation (for example, adding a user to a group) only evicts the affected cache entries while keeping unrelated entries warm. Sites with many workflow-enabled nodes should see a noticeable reduction in database load.

#### Modular frontend architecture

The frontend has been refactored to eliminate cross-cutting imports between the core module and feature modules (documents, release sets, alternate versions). Previously, core had direct dependencies on feature modules to register workspace views, contexts, and config elements. 

Each feature module now registers its own manifests against extension point contracts defined in core, and config/history tabs render dynamically via <umb-extension-slot>. 

This means:
  * Import dependencies flow strictly one-way (feature → core)
  * Adding workflow support for a new entity type requires zero changes to core
  * Config and history tabs appear only when a module has registered relevant extensions for the current entity type

#### Accessibility improvements

* Date inputs, filter dropdowns, and day-range controls now have proper aria-label attributes, improving the experience for screen reader users.

#### Migration reliability

Fixes to improve the reliability of database migrations, particularly for sites upgrading from older versions with large datasets. 

The issues below were resolved as part of [#134](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/134).

* Batched inserts: The legacy v14 migration now processes bulk inserts in batches of 100 rows, preventing timeouts and memory pressure on large tables.
* Orphaned task approvals: History cleanup previously deleted tasks but not their associated approvals. The migration now cleans up orphaned approval records before migrating tasks. The cleanup process itself has been fixed to delete approvals alongside tasks going forward.
* Task ID remapping: After bulk insert reassigns identity values, task-to-approval foreign key relationships are now correctly preserved via an old-to-new ID mapping.
* Duplicate date shift: The UTC date migration was applying the timezone offset to ExpireDate twice and never migrating UpdateDate. Both columns are now migrated correctly.
* Scalar query fix: A permission count query was using ExecuteAsync instead of ExecuteScalarAsync, potentially causing incorrect permission revocation during migration.
* Entity type backfill: A new migration seeds EntityType and EntityKey on existing workflow instances where those columns were left null from a prior migration.
* Extensive logging: All migration steps now log at Information level with row counts and progress, making migration troubleshooting much easier.

#### Bug fixes

* Culture/segment variation in alternate versions: Properties that don't vary by culture or segment were incorrectly receiving culture/segment values from individual property records rather than from the version's own variation settings. Invariant properties no longer receive spurious culture/segment values. [#136](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/136)
* Missing node name in workspace detail: The node name could be null in the workspace detail modal when it wasn't populated from the tasks query. The scaffold now falls back to the already-fetched content slim record [#137](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/137)
* SignalR route registration: Hub routes are now registered via the `Endpoints` property of `UmbracoPipelineFilter` instead of `PostPipeline`, aligning with the correct Umbraco pipeline API.
* Translation typo: Fixed in an approval groups permission label. [#135](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/135)
* Missing content review configuration: The document-level configuration for content review was not displaying correctly in the document workspace. Content review configuration querying has been refactored and should deliver performance improvements. [#133](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/133)

#### UI improvements

* Approval groups table: Membership and permissions columns share a common base element, eliminating duplicated rendering logic. Column text no longer wraps unexpectedly.
* Instances table: Progress and requested-by columns styles updated to prevent layout shifts.
* Task list: Nested tasks with NOT_REQUIRED status no longer show a redundant status tag when their parent also has that status.

### [17.1.1](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.1.1) (March 2 2026)
* Fixes a bug where content scheduling via workflow approval could result in a key conflict exception, causing workflow initiation to fail [#132](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/132)
* Fixes Document Type filtering in Content Review configuration. A Document Type should be considered valid if it is not an Element, and has at least one property [#131](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/131)

### [17.1.0](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.1.0) (February 19 2026)
* Improves culture variation handling in email template generation
* Improves culture variation handling when scheduling release/expiry via workflow approval
* UI improvements for approval group workspace
* Adds missing email translations
* Introduces RazorLight for email template rendering. This fixes rendering issues when running in a hosted service in Production runtime mode.
* Fixes a bug where fallback email templates were not being detected and assigned (if the requested culture template did not exist)[#128] (https://github.com/umbraco/Umbraco.Workflow.Issues/issues/128)

### [17.0.2](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.0.2) (December 19, 2025)
* Fixes a bug where email templates were not compiled, resulting in emails failing to send [#124](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/124)
* Fixes async blocking code in email body generation
* Fixes a bug where changes to Document Type variance prevented updating properties on an alternate version

### [17.0.1](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.0.1) (December 11, 2025)
* Fixes a bug where removing document approval steps did not persist the changes [#122](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/122)
* Fixes a bug where the request-approval action was not displaying for new documents, where the new-document approval workflow had been configured [#121](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/121)
* Fixes a bug where adding an approval group would result in an error due a failing key-to-id map [#120](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/120)
* Fixes a bug where deleting content or document types did not complete correctly due to a missing scope [#119](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/119)

### [17.0.0-rc](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F17.0.0-rc) (November 7, 2025)

* Compatibility with Umbraco 17-rc.
* Introduces granular permissions model.
* Updates all persistence operations to use scoped transactions.
* Moves Workflow settings from `/workflow` to `/settings`. This change allows users to access  `/workflow` without exposing low-level settings.
* Updates all DateTimes to UTC, in line with changes made in the CMS.

## Legacy release notes

You can find the release notes for versions out of support in the [Legacy documentation on GitHub](https://github.com/umbraco/UmbracoDocs/blob/umbraco-eol-versions/11/umbraco-workflow/release-notes.md)
