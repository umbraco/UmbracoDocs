# Dropdown

`Schema Alias: Umbraco.DropDown.Flexible`

`UI Alias: Umb.PropertyEditorUi.Dropdown`

`Returns: String` or `IEnumerable<string>`

Displays a list of preset options. Editors see the label of each option. Either a single value or multiple values (formatted as a collection of strings) can be returned.

## Settings

### Enable multiple choice

If enabled, editors will be able to select multiple values from the dropdown otherwise only a single value can be selected.

### Add options

Each option has a label and a value:

* **Label**: the text shown to editors in the dropdown list. Every option must have its own unique label.
* **Value**: the text saved on the content and returned in templates. Each value must be unique.

When you add an option, the value is filled in from the label until you edit the value yourself. You can add, edit, sort, or remove options.

{% hint style="warning" %}
Changing the label of an option doesn't affect existing content. Changing the value does, because content that already uses the option keeps the old value.
{% endhint %}

#### Translate the options

You can translate options in two places:

* **In the backoffice**: enter a localization key as the label, for example `#colors_red`. Editors see the text in their own backoffice language. To learn how to register the keys, see the [Content Type Localization](../../content-types-and-structure/data/defining-content/content-type-localization.md) article.
* **On your website**: use dictionary items that match the option values. For more details, see the [Creating a Multilingual Site](../../../develop-with-umbraco/tutorials/multilanguage-setup.md#translating-multi-value-property-editors) article.

## Data Type Definition Example

![Dropdown-data-type](../../../.gitbook/assets/Dropdown-DataType.png)

## Content Example

### Single Value

![Single dropdown content example](../../../.gitbook/assets/DropdownSingle-Content.png)

### Multiple Values

![Multiple dropdown content example](../../../.gitbook/assets/DropdownMultiple-Content.png)

## MVC View Example

### Single item - without Models Builder

```csharp
@if (Model.HasValue("category"))
{
    <p>@(Model.Value<string>("category"))</p>
}
```

### Multiple items - without Models Builder

```csharp
@if (Model.HasValue("categories"))
{
    var categories = Model.Value<IEnumerable<string>>("categories");
    <ul>
        @foreach (var category in categories)
        {
            <li>@category</li>
        }
    </ul>
}
```

### Single item - with Models Builder

```csharp
@if (!Model.HasValue(Model.Category))
{
   <p>@Model.Category</p>
}
```

### Multiple items - with Models Builder

```csharp
@if (Model.Categories.Any())
{
    <ul>
        @foreach (var category in Model.Categories)
        {
            <li>@category</li>
        }
    </ul>
}
```

## Add values programmatically

See the example below to see how a value can be added or changed programmatically. To update a value of a property editor you need the [Content Service](https://apidocs.umbraco.com/v19/csharp/api/Umbraco.Cms.Core.Services.ContentService.html).

{% hint style="info" %}
The example below demonstrates how to add values programmatically using a Razor view. However, this is used for illustrative purposes only and is not the recommended method for production environments.
{% endhint %}

```csharp
@using Umbraco.Cms.Core.Serialization
@using Umbraco.Cms.Core.Services
@inject IContentService ContentService
@inject IJsonSerializer Serializer
@{
    // Create a variable for the GUID of the page you want to update
    var guid = Guid.Parse("32e60db4-1283-4caa-9645-f2153f9888ef");

    // Get the page using the GUID you've defined
    var content = ContentService.GetById(guid); // ID of your page

    // Set the value of the property with alias 'categories'. 
    content.SetValue("categories", Serializer.Serialize(new[] { "news" }));

    // Save the change
    ContentService.Save(content);
}
```

Although the use of a GUID is preferable, you can also use the numeric ID to get the page:

```csharp
@{
    // Get the page using it's id
    var content = ContentService.GetById(1234); 
}
```

If Models Builder is enabled you can get the alias of the desired property without using a magic string:

```csharp
@using Umbraco.Cms.Core.PublishedCache
@inject IPublishedContentTypeCache PublishedContentTypeCache
@{
    // Set the value of the property with alias 'categories'
    content.SetValue(Home.GetModelPropertyType(PublishedContentTypeCache, x => x.Categories).Alias, Serializer.Serialize(new[] { "news" }));
}
```
