# Checkbox List

`Schema Alias: Umbraco.CheckBoxList`

`UI Alias: Umb.PropertyEditorUi.CheckBoxList`

`Returns: IEnumerable<string>`

Displays a list of preset options as a list of checkbox controls. Editors see the label of each option. The values of the selected options are saved and returned as a collection of strings.

## Settings

### Add options

Each option has a label and a value:

* **Label**: the text shown to editors next to the checkbox. Every option must have its own unique label.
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

![True/Checkbox List Definition](../../../.gitbook/assets/checkbox-list-setup.png)

## Content Example

![Checkbox List Example](../../../.gitbook/assets/checkbox-list-content.png)

## MVC View Example

### Without Models Builder

```csharp
@{
    if (Model.HasValue("superHeros"))
    {
        <ul>
            @foreach (var item in Model.Value<IEnumerable<string>>("superHeros"))
            {
                <li>@item</li>
            }
        </ul>
    }
}
```

### With Models Builder

```csharp
@{
    if (Model.SuperHeros.Any())
    {
        <ul>
            @foreach (var item in Model.SuperHeros)
            {
                <li>@item</li>
            }
        </ul>
    }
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

    // Set the value of the property with alias 'superHeroes'.
    content.SetValue("superHeroes", Serializer.Serialize(new[] { "umbraco", "codegarden" }));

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
    // Set the value of the property with alias 'superHeroes'
    content.SetValue(Home.GetModelPropertyType(PublishedContentTypeCache, x => x.SuperHeroes).Alias, Serializer.Serialize(new[] { "umbraco", "codegarden" }));
}
```
