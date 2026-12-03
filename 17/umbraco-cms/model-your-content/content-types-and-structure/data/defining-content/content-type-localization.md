---
description: Set up localization for Document Types, Element Types, Media Types, and Member Types in the Umbraco backoffice.
---

# Content Type Localization

The Umbraco backoffice is localized to match the [user's configured UI Culture](../../../../develop-with-umbraco/tutorials/multilanguage-setup.md#changing-the-default-backoffice-language-of-a-user).

You can localize the text you enter when defining Document Types, [Element Types](document-type-options.md#element-type), [Media Types](../../backoffice/README.md#media-types), and [Member Types](../../backoffice/README.md#member-types). You can apply localization to:

* Content type names and descriptions.
* Property names and descriptions.
* Custom property validation messages.
* Tab and group names.

Setting up localization for content types is a three-step process:

* Register the localization files via [a new manifest 'umbraco-package.json' file](../../../../extend-your-project/backoffice-extensions/extending-overview/extension-types/localization.md#registering-localization).
* Create the localizations in [user defined localization files](../../../../extend-your-project/backoffice-extensions/extending-overview/extension-types/localization.md#the-localization-file).
* Apply the localizations to the content type.

{% hint style="info" %}
Localization keys also work in other names and labels across the backoffice, not only in content types. For more information, see the [Backoffice Localization](../../../../extend-your-project/backoffice-extensions/foundation/localization.md) article.
{% endhint %}

## Registering localization files

To register localizations, you must create a new manifest using an `umbraco-package.json` file.

{% hint style="info" %}
The `umbraco-package.json` file is only registered when placed directly in the `/App_Plugins/` or `/App_Plugins/{SubFolderName}` folder. It will not be recognized in nested subfolders.
{% endhint %}

{% code title="umbraco-package.json" %}
```json
{
  "name": "Content Type Localization",
  "extensions": [
    {
      "type": "localization",
      "alias": "ContentType.Localize.En",
      "name": "English",
      "meta": {
        "culture": "en"
      },
      "js": "/App_Plugins/ContentTypeLocalization/content-type-en.js"
    }
  ]
}
```
{% endcode %}

## Creating localizations

Once you have registered the localization file, you can add your localization texts for use in content types. The following localizations are used for the samples in this article:

{% code title="content-type-en.js" lineNumbers="true" %}
```js
export default {
    contentTypes: {
        article: 'Article page',
        article_desc: 'A textual, article-like page on the site. Use this as the main type of content.',
        landing: 'Landing page',
        landing_desc: 'An inviting, very graphical page. Use this as an entry point for a campaign, and supplement with Article pages.'
    },
    tabs: {
        content: 'Page content',
        seo: 'SEO configuration',
    },
    groups: {
        titles: 'Page titles'
    },
    properties: {
        title: 'Main title',
        title_desc: 'This is the main title of the page.',
        title_message: 'The main title is required for this page.',
        subTitle: 'Sub title',
        subTitle_desc: 'This is the sub title of the page.',
    }
};
```
{% endcode %}

{% hint style="info" %}
Umbraco must be restarted to register the localization manifest. Any subsequent localization text changes will need to be reloaded within the browser.
{% endhint %}

## Applying localizations

The localizations are applied by using the syntax `#{area alias}_{key alias}`. If a key isn't found, the backoffice shows the text as entered, including the `#`.

The following steps use a Document Type as an example:

1. Create a **Document Type with Template** called `#contentTypes_article` with the **alias**: `articlePage`.
2. Under the newly created Document Type, follow these steps:
   * Set the **description** to `#contentTypes_article_desc`.
   * Create a new **tab** called `#tabs_content`.
   * Add a new **group** called `#groups_titles`.
   * Add a **property** called `#properties_title` with **alias** `title`.
     * Set the description to `{#properties_title_desc}`.
     * Use a `TextString` editor.
     * Set the field validation to `mandatory`.
     * Under validation add `{#properties_title_message}`.

{% hint style="info" %}
Property descriptions support [Umbraco Flavored Markdown](../../../property-editors/umbraco-flavored-markdown.md), which uses a different syntax (wrapped in brackets) to avoid conflicts with Markdown headers.
{% endhint %}

![Applying localization to a property](../../../../.gitbook/assets/localization-document-type-editor-validation-v15.png)

3. Add a **property** called `#properties_subTitle` with **alias** `subTitle`.
   * Set the description to `{#properties_subTitle_desc}`.
   * Use a `TextString` editor.
4. Enable `Allow at root` in the **Structure** tab.

![Applying localization to a Document Type](../../../../.gitbook/assets/localization-document-type-editor-v15.png)

When creating and editing the content, you will see that the backoffice now uses the configured localizations.

![Localized document creation dialog](../../../../.gitbook/assets/localization-document-editor-create.png)

5. Create a new "Article" node:

![Localized document editing](../../../../.gitbook/assets/localization-document-editor-v15.png)

6. When trying to save the node without adding the mandatory content, you will see a warning as expected:

![Localized property validation](../../../../.gitbook/assets/localization-document-editor-validation.png)
