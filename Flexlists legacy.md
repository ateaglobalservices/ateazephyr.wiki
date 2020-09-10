Flexlists are named data sources in the portal.  
Flexlists can be defined in both modules or in the database.  
Possible to override parts of the flexlists from the modules by placing a document in the database with the same id, this is done by merging the module flexlist and the database flexlist.  
Both the results from the modules and the database are cached to maintain good performance.

- [Data models](#data-models)
  - [Flexlist](#flexlist)
  - [Flexlist source](#flexlist-source)
- [Translations](#translations)
- [Display modes](#display-modes)
- [Buttons](#buttons)
- [Filters](#filters)
- [Items](#items)
- [Datasource types](#datasource-types)
    - [External](#external)
    - [Forms](#forms)
    - [Hook](#hook)
- [Item overrides](#item-overrides)
- [Hidden items](#hidden-items)
- [No items](#no-items)
- [Examples](#examples)
    - [Hide flexlist items from a module](#hide-flexlist-items-from-a-module)
    - [Add images to flexlist items from a module](#add-images-to-flexlist-items-from-a-module)
    - [Using a flexlist in a form](#using-a-flexlist-in-a-form)

## Data models

### Flexlist
```
{
  "id": "",
  "Name": "",
  "NameTranslations": {},
  "Description": "",
  "DescriptionTranslations": {},
  "DisplayModes": [],
  "Sources": []
}
```

### Flexlist source
```
{
  "Id": "",
  "Name": "",
  "NameTranslations": {},
  "DatasourceType": "",
  "DatasourceUri": "",
  "DatasourceAuthQuery": "",
  "Buttons": [],
  "Filters": [],
  "Items": [],
  "HideSearchBox": false,
  "NoItems": {},
  "HiddenItems": []
}
```

## Translations
Translations are specified as an object using the locale as the key.
```
{
  "en": "English value",
  "sv": "Svenskt värde"
}
```

## Display modes
Display modes defines how the items are presented.  
```
[
  "row2",
  "row3",
  "row4",
  "list",
]
```
By setting `DisplayModes` to `null` the default display modes are used.  
Default values are `row4` and `list`. 

## Buttons
```
{
  ...
  "Buttons": [
    {
      "Id": "",
      "Icon": "",
      "Navigate": "",
      "Text": {}
    }
  ],
  ...
}
```
`Icon` is specified as an foundation icons or font awesome value, ex: `fi-plus` or `fas fa-dog`.  
`Navigate` is specified as an absolut or relative url.  
`Text` is specified as [translations](#translations).  

## Filters
```
{
  ...
  "Filters": [
    {
      "Id": "",
      "Type": "",
      "Value": null,
      "Text": {}
    }
  ],
  ...
}
```
`Type` is specified as either `switch`, `header` or `line`.  
`Value` is specified as any type of object, switches use booleans `true` or `false`.  
`Text` is specified as [translations](#translations).  

## Items
It's possible to add your own items in combination with datasource items by adding them to the `Items` property.
```
{
  ...
  "Items": [
    {
      "Id": "",
      "Icon": "",
      "Image": "",
      "ImageDisplayMode": "",
      "Color": {
        "light": "#ffffff",
        "dark": "#ffffff"
      },
      "Navigate": "",
      "Text": {},
      "TextIcon": "",
      "Description": {},
      "Menu": [
        {
          "Id": "",
          "Icon": "",
          "Navigate": "",
          "Text": {}
        }
      ],
      "Price": {}
    }
  ],
  ...
}
```
`Text`, `Description` and `Price` are specified as [translations](#translations).  
`Icon` and `TextIcon` are specified as an foundation icons or font awesome value, ex: `fi-plus` or `fas fa-dog`.  
`Navigate` is specified as an absolute or relative url. 
`Image` is an absolute or relative url. 
`ImageDisplayMode` is "contain" to set background sizing style to "contain", or anything else to keep default, which is "cover".

## Datasource types
The `DatasourceType` defines how the datasource items will be loaded, each type will load its items differently in combination with the `DatasourceUri` and/or `DatasourceAuthQuery`.

#### External
Loads the flexlist items from an external source via an http request.
```
{
  ...
  "DatasourceType": "External",
  "DatasourceUri": "https://path/to/external/service",
  ...
}
```

The request that is sent to the external datasource is the following
```
POST
{
  "filterValues": {
    "id": "value",
  },
  "locale": "",
  "selectedTab": "",
}
``` 

Response from the external datasource should be an array of `Item`, same as when adding custom items.
```
[
  {
    "Id": "",
    "Icon": "",
    "Image": "",
    "Color": {},
    "Navigate": "",
    "Text": {},
    "TextIcon": "",
    "Description": {},
    "Menu": [],
    "Price": {}
  }
]
```

#### Forms
Loads forms and converts them to flexlist items, forms will be loaded from both modules and database. To add images and menu buttons to the items use the `ItemOverrides`.
```
{
  ...
  "DatasourceType": "Forms",
  "DatasourceAuthQuery": "",
  ...
}
```

It's possible to filter forms based on an AuthQuery.
```
{
  ...
  "DatasourceAuthQuery": "Form.Id == \"form-id\"",
  ...
}
```

#### Hook
Loads the flexlist items from an hook.
```
{
  ...
  "DatasourceType": "Hook",
  "DatasourceUri": "hood-id",
  ...
}
```

The inputs values sent to the hook are the following
```
{
  "filterValues": {
    "id": "value",
  },
  "locale": "",
  "selectedTab": "",
}
```

Result from the hook should be an array of `Item`, same as when adding custom items.
```
[
  {
    "Id": "",
    "Icon": "",
    "Image": "",
    "Color": {},
    "Navigate": "",
    "Text": {},
    "TextIcon": "",
    "Description": {},
    "Menu": [],
    "Price": {}
  }
]
```


## Item overrides
To change datasource items you can add the item id to the `Items` with the desired new values, only add the values that you want to change, see examples of [how to add images](#add-images-to-flexlist-items-from-a-module).
```
{
  ...
  "Items": [
    {
      "Id": "",
      "Icon": "",
      "Image": "",
      "Color": {},
      "Navigate": "",
      "Text": {},
      "TextIcon": "",
      "Description": {},
      "Menu": [],
      "Price": {}
    }
  ],
  ...
}
```

## Hidden items
In some cases one or more of the flexlist items should not be visible in the flexlist, mostly flexlist items from the modules, in these cases specific flexlist items can be hidded by adding their id to the `HiddenItems`.
```
{
  ...
  "HiddenItems": [
    "item-id"
  ],
  ...
}
```

## No items
To display a custom message when no items are found add the following to `NoItems`.
```
{
  ...
  "NoItems": {
    "Icon": "",
    "Text": {
      "sv": "",
      "en": ""
    },
    "Button": {
      "Id": "",
      "Icon": "",
      "Navigate": "",
      "Text": {
        "sv": "",
        "en": ""
      }
    }
  },
  ...
}
```

## Examples

#### Hide flexlist items from a module
Add the following document to the database
```
{
  "id": "flexlist-id",
  "Sources": [
    {
      "Id": "",
      "HiddenItems": [
        "item-id"
      ],
    }
  ],
  "DocumentType": "Flexlist",
  "DocumentVersion": "1.0"
}
```

#### Add images to flexlist items from a module
Add the following document to the database
```
{
  "id": "flexlist-id",
  "Sources": [
    {
      "Id": "",
      "items": [
        {
          "Id": "",
          "Image": "https://path/to/image"
        }
      ]
    }
  ],
  "DocumentType": "Flexlist",
  "DocumentVersion": "1.0"
}
```

#### Using a flexlist in a form
To use a flexlist in a form specify `/api2/flexlists/flexlist-id` as the `DefaultValue` in the flexlist `FormElement`.
