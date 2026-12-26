---
description: Information on the content settings section
---

# Content Settings

Content settings contains a handful of settings related to the content in the CMS. It includes settings such as allowed upload files, image settings, and much more. All the values in the content settings has default values, so all configuration is optional.

The following snippet will give an overview of the keys and values in the content section including the default values:

```json
"Umbraco": {
  "CMS": {
    "Content": {
      "ContentVersionCleanupPolicy": {
        "EnableCleanup": false,
        "KeepAllVersionsNewerThanDays": 7,
        "KeepLatestVersionPerDayForDays": 90
      },
      "AllowEditInvariantFromNonDefault": false,
      "AllowedMediaHosts":  [],
      "AllowedUploadedFileExtensions": [],
      "DisableDeleteWhenReferenced": false,
      "DisableUnpublishWhenReferenced": false,
      "DisallowedUploadedFileExtensions": ["ashx", "aspx", "ascx", "config", "cshtml", "vbhtml", "asmx", "air", "axd", "xamlx"],
      "Error404Collection": [],
      "BackOfficeFavicon": "backoffice/assets/favicon.svg",
      "BackOfficeLogo": "assets/logo.svg",
      "BackOfficeLogoAlternative": "assets/logo_blue.svg",
      "Imaging": {
        "ImageFileTypes": ["jpeg", "jpg", "gif", "bmp", "png", "tiff", "tif", "webp"],
        "AutoFillImageProperties": [
          {
            "Alias": "umbracoFile",
            "ExtensionFieldAlias": "umbracoExtension",
            "HeightFieldAlias": "umbracoHeight",
            "LengthFieldAlias": "umbracoBytes",
            "WidthFieldAlias": "umbracoWidth"
          }
        ]
      },
      "LoginBackgroundImage": "assets/login.jpg",
      "LoginLogoImage": "assets/logo_light.svg",
      "LoginLogoImageAlternative": "assets/logo_dark.svg",
      "Notifications": {
        "DisableHtmlEmail": false,
        "Email": null
      },
      "PreviewBadge": "<b>My HTML here</b>",
      "ResolveUrlsFromTextString": false,
      "SortChildrenByFieldFiresNotifications": false,
      "ShowDeprecatedPropertyEditors": false,
      "ShowDomainWarnings": true,
      "ShowUnroutableContentWarnings": true,
      "EnableMediaRecycleBinProtection": false
    }
  }
}
```

## Root level settings

In the root level section, that is those without a separate sub section like Imaging, you can configure:

### Allow edit invariant from non-default

Invariant properties are properties on a multilingual site that are not varied by culture. This means that they share the same value across all languages added to the website.

When the `AllowEditInvariantFromNonDefault` setting is set to `false` (default) the invariant properties can only be edited and published from the default language. This means you need access to the default language in order to edit the property. You will also need to publish the default language to see changes in the invariant property on your website.

When set to `true` the invariant properties can be edited and published from any language.

### Allowed upload file extensions

If greater control is required than available from the `DisallowedUploadedFileExtensions` setting, this setting can be used to store a list of file extensions. If provided, only files with these extensions can be uploaded via the backoffice.

### Allowed media hosts

By default, only relative URLs are allowed when getting URLs for resized images or thumbnails using the ImagesController. If you need absolute URLs you will have to add the allowed hosts to this list. The value could be `["umbraco.com", "www.umbraco.com", "our.umbraco.com"]`.

### Disable delete when referenced

This setting allows you to specify whether a user can delete content or media items that depend on other items. This also includes any descendants that have dependencies. Setting this to **true** will remove or disable the _Delete_ button.

### Disable unpublish when referenced

This setting allows you to specify whether or not users can unpublish content items that depend on other items or have descendants that have dependencies. Setting this to **true** will disable the _Unpublish_ button.

### Disallowed upload file extensions

This setting consists of a list of file extensions that editors shouldn't be allowed to upload via the backoffice.

### Error 404 collection

In case of a 404 error (page not found) Umbraco can return a default page instead. This is set here. Notice you can also set a different error page, based on the current culture so a 404 page can be returned in the correct language.

```json
"Error404Collection": [
  {
    "ContentId": 1,
    "Culture": "en-US"
  }
]
```

The above example shows what you need to do if you only have a single site that needs to show a custom 404 page. You specify which node that should be shown when a request for a non-existing page is being made. You can specify the node in three ways:

1. Enter the nodes **id** (`"ContentId": 1`)
2. Enter the node's **GUID** (`"ContentKey": "4f96ffdd-b969-46a8-949e-7935c41fabc0"`)
3. Use [IContentLastChanceFinder](../tutorials/custom-error-page.md#set-a-custom-404-page-using-icontentlastchancefinder) to find the node.

{% hint style="info" %}
* Ids are usually local to the specific solution (so won't point to the same node in two different environments if you're using Umbraco Cloud).
* GUIDs are universal and will point to the same node on different environments, provided the content was created in one environment and deployed to the other(s).
{% endhint %}

If you have multiple sites, with different cultures, setup in your tree then you will need to setup the errors section like below:

```json
"Error404Collection": [
  {
    "ContentId": 1,
    "Culture": "default"
  },
  {
    "ContentId": 200,
    "Culture": "en-US"
  }]
```

If you have more than two sites and forget to add a 404 page and a culture, the default page will act as fallback. Same happens if you for some reason forget to define a hostname on a site.

### Backoffice favicon

{% hint style="info" %}
The `BackOfficeFavicon` setting is available from Umbraco 17.10.
{% endhint %}

You can specify your own favicon for the backoffice and the login screen here. This path is relative to the `wwwroot/umbraco` path. The default location is: `wwwroot/umbraco/backoffice/assets/favicon.svg`.

To use the `favicon.ico` file in the root of `wwwroot`, set the value to `../favicon.ico`.

### Backoffice logo

This setting can be used to set a custom image path to replace the Umbraco logo in the backoffice header. This path is relative to the `wwwroot/umbraco` path. The default location is: `wwwroot/umbraco/assets/logo.svg`.

This logo is also shown on the page displayed when a site has no published content.

### Backoffice logo (alternative)

This setting can be used to set a custom image path for the alternative backoffice logo. The alternative logo is shown on light-themed screens, such as the installer and the backoffice error screen. This path is relative to the `wwwroot/umbraco` path. The default location is: `wwwroot/umbraco/assets/logo_blue.svg`.

### Hide backoffice logo

The `HideBackOfficeLogo` setting is obsolete and has no effect. To change the logo, use the `BackOfficeLogo` setting instead.

### Login background image

You can specify your own background image for the login screen here. Decorative curves are shown on top of the image. To recolor or hide them, see the [Custom CSS](../../model-your-content/content-types-and-structure/backoffice/login.md#custom-css) section of the Login screen article.

On screens narrower than 900px, the image is hidden and the `LoginLogoImageAlternative` logo is shown on a plain background instead.

This path is relative to the `wwwroot/umbraco` path. The default location is: `wwwroot/umbraco/assets/login.jpg`.

### Login logo image

You can specify your own image for the small logo in the top left corner of the login screen. This path is relative to the `wwwroot/umbraco` path. The default location is: `wwwroot/umbraco/assets/logo_light.svg`.

### Login logo image (alternative)

You can specify your own alternative image for the small logo in the top left corner of the login screen. The alternative image is shown on light backgrounds (for example for mobile resolutions). This path is relative to the `wwwroot/umbraco` path. The default location is: `wwwroot/umbraco/assets/logo_dark.svg`.

### Preview badge

{% hint style="info" %}
The `{3}` placeholder is available from Umbraco 17.7.
{% endhint %}

This setting customizes the markup that renders the preview badge when previewing content. The value is a format string with the following placeholders:

* `{0}`: the backoffice path.
* `{1}`: the URL of the previewed page.
* `{2}`: the key of the previewed content item.
* `{3}`: a `nonce` attribute for the current request, or an empty string when no nonce is available.

The `{3}` placeholder renders as `nonce="…"`, including the leading space. Place it directly after the tag name, without a space, for example `<script{3}`.

The default markup is:

```html
<script{3} src="{0}/website/preview.js"></script>
<umb-website-preview path="{0}" url="{1}" unique="{2}"></umb-website-preview>
```

To turn off the preview badge, set the value to an empty string. If a custom value does not include `{3}`, Umbraco logs a warning at startup.

{% hint style="info" %}
If your site uses a nonce-based Content Security Policy, keep `{3}` on any `<script>` tag in custom markup. Otherwise, the policy blocks the badge. For more information, see the [Content Security Policy (CSP) nonces](../../run-in-production/infrastructure-and-ops/health-check/guides/contentsecuritypolicy.md#csp-nonces) section.
{% endhint %}

### Resolve URLs from text string

This setting is used when you're running Umbraco in virtual directories. Setting this to true can increase render time for pages with a large number of links. However, this is required if Umbraco is running in a virtual directory.

### Sort children by field fires notifications

Sorting by a field is available through the Management API, which can reorder a node's entire set of children in a single operation. This is an alternative mechanism to the per-item sort currently supported via the backoffice.

By default (`false`), the children are reordered in a performant "set-based" operation. A single audit entry is written, but no per-item save/sort notifications are fired. As a result, webhooks that depend on notifications are not triggered.

Set this to `true` to restore per-item save/sort notifications (and the webhooks that depend on them). This follows the per-item sort path, accepting the additional performance cost on nodes with many children.

### Show deprecated property editors

This setting is used for controlling whether or not the Data Types marked as obsolete should be visible in the dropdown when creating new Data Types.

By default this is set to `false`. To make the obsolete data types visible in the dropdown change the value to `true`.

### Show domain warnings

If you do not configure Domains for each language in a multilingual site then every time you publish your content you get this warning:

`Content published: Domains are not configured for multilingual site, please contact an administrator, see log for more information.`

If you have a use case for not setting the domains, you can set this setting **ShowDomainWarnings** to `false` to stop the warning from displaying.

### Show unroutable content warnings

If your routing setup leads to more than one document having the same URL, on publish a warning will be displayed:

`Content published: The document does not have a URL, possibly due to a naming collision with another document. More details can be found under Info.`

To suppress these warnings, set this option to `false`.

### Enable media recycle bin protection

By default, when media is moved to the recycle bin, the files are still accessible at their previous public URL. They will only be unavailable once the recycle bin is emptied or the media item is fully deleted.

If this is a concern, setting `EnableMediaRecycleBinProtection` to `true` will avoid this. On moving a media item to the recycle bin, the file extension will be changed. The change will be reverted if the media item is restored to its original location.

Separately, a middleware component will be enabled to prevent access to these renamed files if the user is not logged into the backoffice.

When enabling this option, ensure that the media recycle bin is initially empty.

This option may be enabled by default from Umbraco version 18.

## Content version cleanup policy

The global settings for the scheduled job which cleans historic content versions. These settings can be overridden per Document Type.

Current draft and published versions will never be removed, nor will individual content versions which have been marked as "preventCleanup".

See [Content Version Cleanup](content-version-cleanup.md) for more details on overriding configuration and preventing cleanup of specific versions.

```json
"ContentVersionCleanupPolicy": {
  "EnableCleanup": false,
  "KeepAllVersionsNewerThanDays": 7,
  "KeepLatestVersionPerDayForDays": 90,
  "MaxVersionsToDeletePerRun": 50000
}
```

If you don't wish to retain any content versions except for the current draft and currently published you can set both of the "keep" settings values to 0. After doing this, the next time the scheduled job runs (hourly) all non-current versions (except those marked "prevent cleanup") will be removed.

### Enable cleanup

When `true` a scheduled job will delete historic content versions that are not kept according to the policy every hour.

When `false`, the scheduled job will never delete any content versions regardless of overridden settings for a Document Type.

This defaults to `false` when not set in the configuration which will be the case for those upgrading from v9.0.0. However, the dotnet new template will supply an `appsettings.json` with the value set to true for all sites starting from Umbraco 9.1.0.

### Keep all versions newer than days

All versions that fall in this period will be kept.

### Keep latest version per day for days

For content versions that fall in this period, the most recent version for each day is kept. All previous versions for that day are removed unless marked as preventCleanup.

This variable is independent of `KeepAllVersionsNewerThanDays`, if both were set to the same value `KeepLatestVersionPerDayForDays` would never apply as `KeepAllVersionsNewerThanDays` is considered first.

### Maximum versions to delete per run

{% hint style="info" %}
`MaxVersionsToDeletePerRun` was added in Umbraco 17.4.
{% endhint %}

This setting controls how many content versions are processed in a single cleanup run. When more eligible versions exist than this limit, the remainder will be cleaned up in subsequent hourly runs. This allows large version histories to be cleaned incrementally without overwhelming the database.

Set to 0 to disable the limit and process all eligible versions in a single run.

## Imaging

This section is used for managing how Umbraco handles images, allowed attributes and, which properties of an image that should be automatically updated on upload.

```json
"Imaging": {
  "ImageFileTypes": ["jpeg", "jpg", "gif", "bmp", "png", "tiff", "tif", "webp"],
  "AutoFillImageProperties": {
    "Alias": "umbracoFile",
    "WidthFieldAlias": "umbracoWidth",
    "HeightFieldAlias": "umbracoHeight",
    "LengthFieldAlias": "umbracoBytes",
    "ExtensionFieldAlias": "umbracoExtension"
  }
}
```

Let's break it down.

### Image file types

This is a list of the native image file extensions that Umbraco recognizes as images. It is used, for example, to determine whether an uploaded file needs format conversion, and to validate images uploaded as user avatars.

The built-in default value is:

```json
"ImageFileTypes": ["jpeg", "jpg", "gif", "bmp", "png", "tiff", "tif", "webp"]
```

{% hint style="warning" %}

Any values you set for `ImageFileTypes` in `appsettings.json` are **added to** these built-in defaults. They do not replace them.

This is due to how .NET binds collection-based configuration. The configured values are appended to the existing (default) contents, rather than replacing them. As a result, leaving a built-in type out of your configured list does not remove it.

{% endhint %}

To remove a built-in type, or to take full control of the list, configure the setting in code. There, the collection can be replaced or modified directly. Add the following to `Program.cs`:

```csharp
using Microsoft.Extensions.DependencyInjection;
using Umbraco.Cms.Core.Configuration.Models;

builder.Services.PostConfigure<ContentSettings>(settings =>
{
    // Replace the whole list with an explicit set:
    settings.Imaging.ImageFileTypes = new HashSet<string> { "jpeg", "jpg", "png" };

    // ...or remove a specific built-in type:
    // settings.Imaging.ImageFileTypes.Remove("webp");
});
```

`PostConfigure` runs after configuration has been bound, so it operates on the final (merged) collection and can both add and remove entries.

### Auto fill image properties

You can define what properties should be automatically updated when an image is being uploaded. This means that if you decide to rename the default **umbracoWidth** and **umbracoHeight** properties the values in **`"WidthFieldAlias"`** and **`"HeightFieldAlias"`** need to be updated. This needs to happen in order to automatically populate the values when the image is being uploaded.

### Custom media document

If you need to create a custom Media Type to handle images you need to add another object using the custom Media Type alias. Like below. Keep in mind that the width and height attributes have also been changed in this example.

```json
"Imaging": {
  "ImageFileTypes": ["jpeg", "jpg", "gif", "bmp", "png", "tiff", "tif", "webp"],
  "AutoFillImageProperties": [
    {
      "Alias": "umbracoFile",
      "WidthFieldAlias": "umbracoWidth",
      "HeightFieldAlias": "umbracoHeight",
      "LengthFieldAlias": "umbracoBytes",
      "ExtensionFieldAlias": "umbracoExtension"
    },
    {
      "Alias": "customImage",
      "WidthFieldAlias": "width",
      "HeightFieldAlias": "height",
      "LengthFieldAlias": "umbracoBytes",
      "ExtensionFieldAlias": "umbracoExtension"
    }
  ]
}
```

## Notifications

Umbraco can send out email notifications, set the sender email address for the notifications emails here. To set the SMTP server used to send the emails, edit the standard Simple Mail Transfer Protocol (SMTP) section in the global section, see [global settings](globalsettings.md) for more information.
