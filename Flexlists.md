Flexlists can be defined in both modules or in the database.  
Possible to override parts of the flexlists from the modules by placing a document in the database with the same id, this is done by merging the module flexlist and the database flexlist.  
Both the results from the modules and the database are cached to maintain good performance.

* [Data model](#data-model)
* [Translations](#translations)
* [Display modes](#display-modes)
* [Tabs](#tabs)
* [Buttons](#buttons)
* [Filters](#filters)
* [Items](#items)
* [Datasource types](#datasource-types)
  * [External](#external)
  * [Forms](#forms)
  * [Hook](#hook)
* [Item overrides](#item-overrides)
* [Hidden items](#hidden-items)
* [No items](#no-items)
* [Examples](#examples)

## Data model
```
{
  "id": "",
  "Name": "",
  "NameTranslations": {
    "sv": "",
    "no": ""
  },
  "Description": "",
  "DescriptionTranslations": {
    "sv": "",
    "no": ""
  },
  "DatasourceType": "",
  "DatasourceUri": "",
  "DatasourceAuthQuery": "",
  "DisplayModes": [],
  "Tabs": [],
  "Buttons": [],
  "Filters": [],
  "Items": [],
  "HideSearchBox": false,
  "NoItems": null,
  "ItemOverrides": {},
  "HiddenItems": []
}
```

## Translations
Both name and description supports translations, these are specified using a simple locale as the key.  

Example: If the `NameTranslations` contain the locale of the user then the specified translation will be displayed instead of the `Name`.

## Display modes
Display modes specifies how the items are presented.  
By setting `DisplayModes` to `null` the default display modes are used.  

#### Default display modes
```
[
  "row2",
  "row3",
  "row4",
  "list",
]
```

## Tabs
```
{
  ...
  "Tabs": [
    {
      "Id": "",
      "Text": {
        "sv": "",
        "en": ""
      }
    }
  ],
  ...
}
```

## Buttons
```
{
  ...
  "Buttons": [
    {
      "Icon": "",
      "Navigate": "",
      "Text": {
        "sv": "",
        "en": ""
      }
    }
  ],
  ...
}
```

## Filters
```
{
  ...
  "Filters": [
    {
      "Id": "",
      "Type": "switch",
      "Value": true,
      "Text": {
        "sv": "",
        "en": ""
      }
    }
  ],
  ...
}
```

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
      "Color": {
        "light": "#ffffff",
        "dark": "#ffffff"
      },
      "Navigate": "/secure/forms/request/form-id",
      "Text": {
        "sv": "",
        "en": ""
      },
      "TextIcon": "",
      "Description": {
        "sv": "",
        "en": ""
      },
      "Menu": [
        {
          "Icon": "",
          "Navigate": "",
          "Text": {
            "sv": "",
            "en": ""
          }
        }
      ],
      "Price": {
        "sv": "",
        "en": ""
      }
    }
  ],
  ...
}
```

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
To change datasource items you can add the item id to the `ItemOverrides` with the desired new values, only add the values that you want to change, see examples of [how to add images](#add-images-to-flexlist-items-from-a-module).
```
{
  ...
  "ItemOverrides": {
    "item-id": {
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
  },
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
  "HiddenItems": [
    "item-id"
  ],
  "DocumentType": "flexlist",
  "DocumentVersion": "1.0"
}
```

#### Add images to flexlist items from a module
Add the following document to the database
```
{
  "id": "flexlist-id",
  "ItemOverrides": [
    "item-id": {
      "Image": "https://path/to/image"
    }
  ],
  "DocumentType": "flexlist",
  "DocumentVersion": "1.0"
}
```

#### Using a flexlist in a form
To use a flexlist in a form specify `/api2/flexlists/flexlist-id` as the `DefaultValue` in the flexlist `FormElement`.
