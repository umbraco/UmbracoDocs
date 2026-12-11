---
description: Navigate the content tree from your Razor views to render content from other pages.
---

# Traversal

Traversal means moving through the content tree relative to a known item. For example, you can list the children of the current page or find the root of the site. This article shows how to get a starting point and how to move from there in your Razor views.

## Getting a starting point

In most views, you already have a starting point:

* `Model` is the current page.
* Document and media picker properties return the picked items as `IPublishedContent`, for example the [Document Picker](../../../model-your-content/property-editors/built-in-umbraco-property-editors/document-picker.md) and [Media Picker](../../../model-your-content/property-editors/built-in-umbraco-property-editors/media-picker-3.md).

To get a specific item, use `UmbracoHelper` with the item's key:

{% code title="Views/ContentPage.cshtml" %}

```csharp
@{
    var homePage = Umbraco.Content(Guid.Parse("ca4249ed-2b23-4337-b522-63cabe5587d1"));
    var logo = Umbraco.Media(Guid.Parse("b7b6a8bb-2d3b-4c6e-9d3c-6e0a1f2b3c4d"));
}
```

{% endcode %}

For more information, see the [UmbracoHelper](umbracohelper.md) and [UDI Identifiers](udi-identifiers.md) articles.

{% hint style="info" %}
Use keys or UDIs to reference content. When you sync content between environments, for example with Umbraco Deploy, integer IDs can differ while keys stay the same.
{% endhint %}

## Traversing

From any `IPublishedContent` item, you can move up, down, or across the content tree with extension methods.

| Direction | Methods |
| --------- | ------- |
| Down | `Children()`, `Descendants()`, `DescendantsOrSelf()` |
| Up | `Parent()`, `Root()`, `Ancestor()`, `Ancestors()`, `AncestorOrSelf()`, `AncestorsOrSelf()` |
| Across | `Siblings()`, `SiblingsAndSelf()` |

The methods work the same for content and media. Methods with a plural name return a collection, and methods with a singular name return a single item.

{% code title="Views/ContentPage.cshtml" %}

```csharp
<ul>
    @foreach (var item in Model.Children())
    {
        <li><a href="@item.Url()">@item.Name</a></li>
    }
</ul>
```

{% endcode %}

For a description and example of each method, see the [IPublishedContent Collections](ipublishedcontent/collections.md) article.

## Filtering

The traversal methods return `IEnumerable<IPublishedContent>`, so you can filter and order the results with LINQ. For examples, see the "Filtering, Ordering & Extensions" section of the [IPublishedContent Collections](ipublishedcontent/collections.md) article.

You can also filter while traversing:

* By tree level, for example `Model.Descendants(3)`. See [Filtering by level](ipublishedcontent/collections.md#filtering-by-level).
* By Document Type alias, for example `Model.ChildrenOfType("blogPost")`. See [Filtering by Document Type](ipublishedcontent/collections.md#filtering-by-document-type).

## Examples

### Main navigation

List the visible pages directly below the root of the site.

{% code title="Views/Partials/MainNavigation.cshtml" %}

```csharp
@inherits Umbraco.Cms.Web.Common.Views.UmbracoViewPage

<ul>
    @foreach (var item in Model.Root().Children().Where(x => x.IsVisible()))
    {
        <li><a href="@item.Url()">@item.Name</a></li>
    }
</ul>
```

{% endcode %}

For more information about `IsVisible()`, see [Filtering Conventions](ipublishedcontent/collections.md#filtering-conventions).

### Latest blog posts

List the three newest blog posts from a blog section.

{% code title="Views/Partials/LatestBlogPosts.cshtml" %}

```csharp
@inherits Umbraco.Cms.Web.Common.Views.UmbracoViewPage

@{
    var blog = Model.Root().FirstChildOfType("blog");
}

@if (blog is not null)
{
    <ul>
        @foreach (var post in blog.ChildrenOfType("blogPost").OrderByDescending(x => x.CreateDate).Take(3))
        {
            <li><a href="@post.Url()">@post.Name</a></li>
        }
    </ul>
}
```

{% endcode %}

### Sitemap

For a sitemap that traverses the site with `Children()` up to a configurable depth, see the [Creating an XML Sitemap](../../tutorials/creating-an-xml-site-map.md) tutorial.

## Traversing outside of views

The extension methods work anywhere you have an `IPublishedContent` item, including in your own services. To navigate the tree by key without loading content, use `IDocumentNavigationQueryService`, or `IMediaNavigationQueryService` for media. See the [Custom Class example](../../application-code/backend-and-custom-logic/umbraco-services.md#custom-class-example) in the Umbraco Services article.
