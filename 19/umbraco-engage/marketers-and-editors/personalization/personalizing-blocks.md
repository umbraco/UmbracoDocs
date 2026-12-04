---
description: >-
  Learn how to personalize the content of a block with its page in Umbraco
  Engage 19, and what block personalization does not cover.
---

# Personalizing Blocks

In Umbraco Engage 19, the content of a block can vary by segment. A block follows the personalization of the page the block is on. A visitor who sees the personalized variant of a page also sees the personalized content of the blocks on that page.

You no longer need to personalize a whole block property to change one line inside a block.

Block personalization works with a personalization on a specific page and with a [Single-page A/B Test](../ab-testing/types-of-ab-tests/single-page-ab-test.md). The following property editors are supported, including blocks nested inside other blocks:

* Block List
* Block Grid
* Single Block
* Rich Text Editor

{% hint style="warning" %}
Block personalization in Umbraco Engage 19 has limitations. Read [What block personalization does not cover](#what-block-personalization-does-not-cover) before you build on the feature. Coverage is planned to widen in Umbraco Engage 20.
{% endhint %}

## Enable block personalization

A block is personalized only when three settings are enabled. Enable them in the following order in the **Settings** section.

1. Open the Document Type of the page and enable **Allow segmentation**.
2. Open the Element Type of the block and enable **Allow segmentation**.
3. Open the property on the Element Type that you want to personalize and disable **Shared across segments**.

If one of the three settings is missing, visitors see the default content of the block.

| Setting | Where | What happens without the setting |
| --- | --- | --- |
| **Allow segmentation** | Document Type of the page | The **Personalization** workspace view shows an empty state. No variant can be created. |
| **Allow segmentation** | Element Type of the block | The properties of the block are shared across all segments. |
| **Shared across segments** disabled | Property on the Element Type | The property has one value for all segments. An edit in the personalized variant also changes the default content. |

Leave the block property on the Document Type shared across segments. If the block property itself varies by segment, each segment holds its own complete copy of the blocks.

The Document Type does not need a segmented property of its own. A page whose only segmented properties are inside blocks can be personalized.

## Personalize a block

1. Create a personalized variant for the page. Follow the steps in the [Setting up Personalization](setting-up-personalization.md) article.
2. Select the name of the new variant to open the split-view editor.
3. Open the block in the personalized variant.
4. Enter the personalized value in each property that varies by segment.
5. Click **Save and publish**.

A property inside a block starts empty in the personalized variant. Visitors in the segment see the default value until you enter a personalized value.

When you update a block in the personalized variant, each mandatory property inside the block must have a personalized value. A block that you do not edit in the personalized variant can be published without one.

{% hint style="info" %}
The Content Delivery API in Umbraco 19.0 does not fall back to the default value. A block property without a personalized value is returned as `null`. When you use the Content Delivery API, enter a personalized value for each property that varies by segment.
{% endhint %}

{% hint style="info" %}
On a page that varies by culture, a block property that varies by segment but not by culture has one personalized value for all cultures. The **Personalization** workspace view lists these properties in a warning. To hold a personalized value per culture, set the property to vary by culture on the Element Type.
{% endhint %}

## What block personalization does not cover

### Library Element blocks render default content

A block that references an Element from the Library always renders the default content of the Element. Visitors in a segment see the same content as all other visitors. For more information about these blocks, see the [Reusable Content in Block Editors](https://docs.umbraco.com/umbraco-cms/19.latest/model-your-content/property-editors/built-in-umbraco-property-editors/block-editor/reusable-content-in-block-editors) article.

Umbraco Engage 19 applies personalizations and A/B tests to Documents. A block that holds its own content is part of the Document, so the block follows the personalization of the page. A Library Element is a separate item that the page only references, so no personalization applies to the Element.

Umbraco Engage does not offer segments when you edit an Element in the **Library** section.

Support for Library Element blocks is planned for Umbraco Engage 20, where personalizations can target more than Documents.

### A Library Element block can have personalized settings and default content

A block has two parts: content and settings. The settings of a block are always stored on the page, including the settings of a Library Element block.

If the settings Element Type of a block has a property that varies by segment, the settings follow the personalization of the page. The content of a Library Element block does not. A visitor in a segment can therefore see personalized settings together with default content.

Check the settings Element Type before you use a Library Element block on a personalized page. For example, a background color in the settings can change for a segment, while the text of the block stays the same.

### Analytics are not available per block

Umbraco Engage 19 measures pages, not blocks. Analytics, A/B test results, and personalization reporting show the results for the page as a whole. No figures are available for an individual block or Element.
