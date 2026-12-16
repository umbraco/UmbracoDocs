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

This section contains the release notes for Umbraco Workflow 18, including all changes for this version.

### [18.3.4](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.3.4) (December 16 2026)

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

### [18.3.3](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.3.3) (December 10 2026)

* Fixes the external approval page showing a "Page Not Found" message in the content preview on headless sites. The new `ExternalApprovalPreviewUrlProviderAlias` setting selects a URL provider, and the approval page shows the external preview URL from that provider. Refer to the [External Approval](getting-started/external-approval.md#content-preview) article for details [#204](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/204).
* Fixes **View differences**, the segment selector, and the preview environments menu failing on the external approval page. These features required a Backoffice login, which a reviewer using the approval link does not have.
* The segment selector on the external approval page lists only the segments the content has values for. The preview environments menu shows the selected environment in the approval page instead of opening a new tab.
* The constructor of `ExternalApprovalController` has changed. The previous constructor is obsolete and is removed in Workflow 19. The `Complete` action has moved to the new `CompleteExternalApprovalController`, with no change to the URL.
* Fixes the comment field in the approval request dialog not letting the last character be deleted [#205](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/205).
* The approval request dialog no longer shows a validation message on a mandatory field before the field has been edited. The submit button is disabled while a mandatory field is empty.
* Fixes the approval request dialog not opening for Release Sets. The submit button in the dialog for a Release Set is labeled **Request approval**.
* Fixes the items and tasks in a Release Set not showing.
* Fixes approval groups added to the Release Set workflow configuration being saved but not loaded again.
* While a Release Set is in a workflow, the Release Set workspace shows the **Workflow detail** button and hides **Save** and **Save and publish**. The preview, differences, and attachment actions are not shown in the workflow detail for a Release Set, as they do not apply to Release Sets.
* A new Release Set can't be saved until it has a name. **Save and publish** is hidden until the Release Set has been saved.
* Workflow lists show the name of the Release Set for a Release Set workflow, and link to the Release Set instead of the document workspace.

### [18.3.2](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.3.2) (December 4 2026)

* Fixes the dialog for adding or editing an entry in the **Document Type Actions** section of the content approvals settings not opening on a licensed site.

### [18.3.1](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.3.1) (November 30 2026)

* Rejecting a change opened the "assign to" dialog missing the author's name. The dialog also opened when there was no earlier approval stage to choose from, such as in a single-stage workflow, where a reject should go straight back to the author. Both came from the reject action never learning which task was current, due to the Workflow manager context not resolving [#200](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/200).
* Approving the last stage of a workflow briefly showed the no-permission alert in place of the action buttons, as the modal closed. The actions panel no longer modifies its content if there is no active task, so the modal closes without the message appearing [#201](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/201).

### [18.3.0](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.3.0) (November 17 2026)

* Fixes the scheduled date, status, and type text in workflow emails showing a raw localization key, such as `[scheduledforat]`. The key appeared when the recipient's culture had no translation. The text now falls back to the default culture [#197](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/197).
* Fixes a request that sets only an **Unpublish on** date being labeled as a scheduled publish in the workflow detail panel and the workflow history. The label now describes an unpublish. When both dates are set, the request is still described as a scheduled publish [#198](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/198).
* Fixes sites upgraded from Workflow 17.5.x failing with `Invalid column name 'EntityId'` in the backoffice. The Workflow 18 migration steps that add the action configuration table and the permissions `EntityId` column were skipped for these sites. A new migration step repairs the schema on the next startup, and does nothing on new installs or sites already on Workflow 18.2.x [#199](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/199).
* Resolves security advisory [GHSA-vw5g-jmgg-hw78](https://github.com/umbraco/Umbraco.Workflow.Issues/security/advisories/GHSA-vw5g-jmgg-hw78).
* Resolves security advisory [GHSA-7457-w8c8-jh29](https://github.com/umbraco/Umbraco.Workflow.Issues/security/advisories/GHSA-7457-w8c8-jh29).

### [18.3.0-rc1](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.3.0-rc1) (October 29 2026)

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
* Extends the Email Templates health check to report customized templates that fail to compile. A template carried over from Workflow 17 must have its `@model` updated to the renamed Workflow 18 email model, otherwise it fails to compile.
* Fixes content-type approval configuration for one culture being applied to all other cultures. The configuration now resolves for the requested culture, falling back to the default culture.
* Fixes the installed version label in the Workflow admin dashboard not being localized.

### [18.2.4](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.2.4) (October 13 2026)

#### Adds separate Request publish and Request unpublish actions

The **Request approval** button in the document and element workspaces is now labeled **Request publish**. When **Use workflow for unpublish** is enabled, a **Request unpublish** option is available from the button's menu [#185](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/185).

The request dialog no longer includes the **Action** option. The dialog headline shows the requested action and the document or element name. The **Publish on** date is hidden for unpublish requests.

Other changes to the request actions:

* Adds an **Unpublish** option to the **Request publish** menu for users who can't access the CMS **Save and publish** button. The option is shown when **Use workflow for unpublish** is disabled.
* Requesting an unpublish requires the publish permission when **Require publish for initiate** is enabled. This matches the rule for requesting a publish.
* Fixes the workspace **Unpublish** action ignoring Workflow's visibility rules when **Use workflow for unpublish** is enabled.
* Hides **Request publish** for documents and elements in the recycle bin.
* Preselects the current variant in the request dialog, and marks variants that are already in a workflow.

#### Bug fixes and other changes

* Fixes documents without a default language variant being unable to be sent for approval. A variant now only needs to exist to be submitted, matching the CMS publish rules. When only one variant can be submitted, it is preselected [#194](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/194)
* Allows the author or a Workflow administrator to cancel an approved workflow while its scheduled publish is pending. Cancelling the workflow clears the scheduled release [#188](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/188)
* Hides the **Rollback** action on documents and elements while Workflow locks them. This prevents publishing a version that hasn't been approved [#187](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/187)
* Fixes the empty scheduling section in the approval history details [#190](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/190)
* Reloads the document or element after a workflow is started, actioned, or unlocked. The reload is skipped when there are unsaved changes.

### [18.2.3](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.2.3) (October 9 2026)

* Fixes approval group configuration failing under cultures that use a non-ASCII minus sign, such as Swedish [#186](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/186)

### [18.2.2](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.2.2) (September 30 2026)

* Ensures entity bulk actions are included in Workflow's action-visibility condition [#184](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/184)

### [18.2.1](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.2.1) (September 29 2026)

* Tightens `lock-active-content` setting. When active, content will now be locked at submit, rather than after the first approval. This ensures the comment added at submit always aligns with the content being approved [#180](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/180)
* Normalizes approval group languages when migrating from v13 [#181](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/181)
* Fixes broken collection layout in latest Firefox [#182](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/182)
* Decouples Workflow administrators from the CMS Administrator user group. Workflow administrators can now be assigned from the Workflow settings. A migration populates this setting with the membership of the CMS Administrators group [#183](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/183)

### 18.2.0 (September 24 2026)

{% hint style="warning" %}
Umbraco Workflow 18.2.0 requires Umbraco CMS 18.2.0 or later.
{% endhint %}

The changes below are in addition to those in the release candidates. For everything else in this release, see the `18.2.0-rc` notes.

#### Adds the Content Calendar dashboard

A Content Calendar dashboard is now available in the Content section. It shows scheduled content, Release Sets, and Release Set items by month or week, with links through to each Release Set.

Access is controlled by the new **Read Content Calendar** user permission, which must be granted to user groups that need the dashboard.

#### Bug fixes and other changes

* Fixes items and tasks being left behind when a Release Set is deleted
* Fixes documents that vary by segment only being treated as culture-variant when initiating a workflow
* Returns an accurate error when no workflow is initiated because every requested culture already has an active workflow. Error notifications now show the server's message.

### 18.2.0-rc4 (September 18 2026)

* Fixes the document Publish and Unpublish entity actions skipping Workflow's visibility rules, which could make them available to users who should request approval instead
* Fixes the content calendar week view showing the wrong days after navigating across a month boundary
* Fixes publishing a release set with "Complete all items" updating the set status before its items and tasks

### 18.2.0-rc3 (September 11 2026)

* Replaces the `humanize` dependency with the backoffice's native duration localization in the workflow activity chart

### 18.2.0-rc2 (September 10 2026)

* Fixes inherited approval group members falling out of sync when a CMS user is saved or a user group is deleted
* Fixes reminder emails using server local time instead of UTC when calculating the reminder threshold
* Fixes several Advanced Search issues [#168](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/168):
  * Toggle (boolean) properties and other config-driven editors not receiving their data type configuration
  * Searches by data type or property editor ignoring properties excluded from the search
  * Searches built only from filters returning an error instead of results
  * Block List and Block Grid properties now search their raw value through a text input
  * Results now use a stable, relevance-based order
* Adds pagination to the Advanced Search results table

### [18.2.0-rc1](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.2.0-rc1) (September 7 2026)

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

### 18.1.2 (August 31 2026)

* Fixes culture resolution for external approval using an invariant workflow on a culture-variant document.
* Further improvements to segment display in the change description element.

### [18.1.1](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.1.1)  (August 25 2026)

* Fixes a bug where segments associated with a workflow process could be truncated [#170](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/170)
* Improves display of segments associated with a workflow process, handling documents with multiple segments. Segments are now mapped to their name, rather than displaying the alias only.

### [18.1.0](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.1.0)  (August 20 2026)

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

### 18.0.3 (July 24 2026)

* Fixes a bug where teardown of a required context was not correctly guarded in a specific code path, leaving Workflow unresponsive.

## [18.0.2](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.0.2) (July 17 2026)

* Ensures approval group language is unwrapped from JSON array when sending notifications to a group email [#162](https://github.com/umbraco/Umbraco.Workflow.Issues/issues/162)

### [18.0.1](https://github.com/umbraco/Umbraco.Workflow.Issues/issues?q=is%3Aissue+is%3Aclosed+label%3Arelease%2F18.0.1) (July 9 2026)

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

### 18.0.0 (June 25 2026)

* All changes from 18.0.0-rc1

### 18.0.0-rc1 (June 4 2026)

* Compatibility with Umbraco 18-rc.

#### Element type workflow support

Extends Workflows' multi-stage approval workflow model to the new element content type introduced in Umbraco 18. Element folders are also supported, allowing workflow configuration inheritance down nested element folder hierarchies.

#### Workflow actions

A new extensible action system allows configuring pre-approval and post-approval actions per Document Type. Actions execute automatically before or after a workflow completes, and can optionally block the workflow on failure.

Developers can create custom actions by implementing `IWorkflowAction` or extending `WorkflowActionBase<TConfig>`, and register them via `WorkflowActionCollectionBuilder`. A built-in Webhook action ships as the first implementation, sending a POST request with workflow instance details to a configured URL.

Actions are managed from a dedicated "Document Type Actions" section in the content approvals settings sidebar.

#### Unified configuration model

The permissions system has been consolidated: the split `NodeId`/`ContentTypeId` columns on the permissions table are replaced by a single `EntityId` column paired with an `EntityType` discriminator. The separate config update models (`DocumentConfigUpdateRequestModel`, `DocumentTypeConfigUpdateRequestModel`) are replaced by a unified `ConfigUpdateRequestModel`.

This simplification enables element type support and provides a single API surface for all entity-type configurations.

#### Standalone settings workspaces

Content Approvals, Content Reviews, and Release Sets settings have been converted to standalone workspaces with dedicated URL routes. The previous settings tree is replaced with a menu and sidebar pattern, providing a cleaner, more focused navigation experience.

#### Frontend performance

* Static JavaScript imports replace lazy loading across manifest files, reducing the chunk count by 225 and total JavaScript file size by 21%.
* Core implementations (conditions, contexts, modals, components) are now embedded rather than loaded as lazy chunks, reducing the number of HTTP requests at startup.
* TypeScript enums have been replaced with string-union types, eliminating additional emitted JavaScript.

#### Backend modernization

* Feature-slice namespace reorganization: models and view models previously in flat `Umbraco.Workflow.Core.Models`/`ViewModels` namespaces are now organized into feature-specific namespaces (for example, `ContentApprovals`, `ApprovalGroups`, `Settings`).
* All previously `[Obsolete]` members from v17 have been removed.
* Legacy migrations (pre-v17) removed. Fresh installs use a single `InitialCreate` migration.
* SwaggerGen replaced with `Microsoft.AspNetCore.OpenApi`.

#### Other improvements

* Auto-save before submit: dirty variants are automatically saved before initiating a workflow submission.
* Validate before submit: form validation runs before workflow submission is allowed.
* Localization keys for task statuses updated from integer-based (`status1`-`status10`) to camelCase equivalents matching the `TaskStatusModel` enum names.
* Conditional frontend package registration: licensed features (Alternate Versions, Release Sets) are gated by license state, preventing UI loading for unlicensed features.

## Legacy release notes

You can find the release notes for versions out of support in the [Legacy documentation on GitHub](https://github.com/umbraco/UmbracoDocs/blob/umbraco-eol-versions/11/umbraco-workflow/release-notes.md)
