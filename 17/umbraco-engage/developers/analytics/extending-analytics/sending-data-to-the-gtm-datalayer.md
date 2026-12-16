---
description: >-
  Discover how to push A/B testing and personalization variables from Umbraco
  Engage to the Google Tag Manager (GTM) data layer in Razor templates.
---

# Sending data to the Google Tag Manager (GTM) Datalayer

Umbraco Engage provides a partial view that pushes variables related to A/B testing and personalization to the Google Tag Manager (GTM) data layer.

The following variables are pushed:

* `inabtest: true` - if the visitor participates in an active A/B test on the page; otherwise `false`.

{% hint style="info" %}
This will also be **true** if the visitor is assigned to the "A" variant which is the original page.
{% endhint %}

* `abtestname` - The name of the A/B test the visitor is participating in. If there is no active A/B test, the value will be `null`
* `abtestvariant` - The name of the A/B test variant assigned to the visitor. If there is no active A/B test, the value will be `null`
* `personalized: true` - If personalization is applied to the page for the visitor; otherwise `false`.
* `personalizationname` - The name of the active personalization. If there is no active personalization, the value will be `null`.

To render the partial view in your Razor template, use the following line:

```cs
@Html.Partial("~/Views/Partials/Umbraco.Engage/GTMDataLayerPush.cshtml")
```

This partial will render the following output:

```html
<script>
    window.dataLayer = window.dataLayer || [];
    window.dataLayer.push({
        inabtest: true,
        abtestname: "The name of the AB test",
        abtestvariant: "The name of the AB test variant",
        personalized: true,
        personalizationname: "The name of the personalized variant",
    });
</script>
```

## Source of the partial view

The partial view ships inside the Umbraco Engage package, so the file is not in your project. To change what the view pushes, add your own `GTMDataLayerPush.cshtml` at `Views/Partials/Umbraco.Engage/` in your project. Your file then takes precedence over the file in the package.

Use the source below as a starting point:

{% hint style="info" %}
The partial view last changed in Umbraco Engage 17.3. When you upgrade Umbraco Engage, compare your copy with the source below.
{% endhint %}

{% code title="GTMDataLayerPush.cshtml" %}
```csharp
@inject IAnalyticsVisitorExternalIdHandler ExternalIdHandler
@inject IAnalyticsState AnalyticsState
@inject IAppState AppState

@using System.Net
@using Umbraco.Engage.Infrastructure.Analytics.Collection.Visitor
@using Umbraco.Engage.Infrastructure.Analytics.State
@using Umbraco.Engage.Infrastructure.AppState
@inherits Umbraco.Cms.Web.Common.Views.UmbracoViewPage

@{
    if (AppState.IsEnabled == false)
    {
        return;
    }

    var content = UmbracoContext?.PublishedRequest?.PublishedContent;
    if (content == null)
    {
        return;
    }

    if (!ExternalIdHandler.TryGetExternalId(Context, out bool invalidId, out _) || invalidId)
    {
        return;
    }

    var abTestVariant = AnalyticsState.Pageview?.AbTestVariants?.FirstOrDefault();

    var appliedPersonalization = AnalyticsState.Pageview?.AppliedPersonalization;
    var isPersonalized = appliedPersonalization != null;
}

<script>
    window.dataLayer = window.dataLayer || [];
    window.dataLayer.push({
        inabtest: @(abTestVariant != null ? "true" : "false"),
        abtestname: @Html.Raw(abTestVariant != null ? "\"" + WebUtility.HtmlEncode(abTestVariant.AbTest?.Name) + "\"" : "null"),
        abtestvariant: @Html.Raw(abTestVariant != null ? "\"" + WebUtility.HtmlEncode(abTestVariant.Name) + "\"" : "null"),
        personalized: @(isPersonalized ? "true" : "false"),
        personalizationname: @Html.Raw(isPersonalized ? "\"" + WebUtility.HtmlEncode(appliedPersonalization?.Name) + "\"" : "null"),
    });
</script>
```
{% endcode %}
