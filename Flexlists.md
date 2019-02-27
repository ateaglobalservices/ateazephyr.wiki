Flexlists can be defined in modules or in the database.  
Possible to override parts of the flexlists from the modules by placing a document in the database with the same id, this is done by merging the module flexlist and the database flexlist.  
Both the results from the modules and the database are cached to maintain good performance.

#### Data model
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

#### Translations
Both name and description supports translations, these are specified using a simple locale as the key.  

Example: If the `NameTranslations` contain the locale of the user then the specified translation will be used instead of the `Name`.

#### Adding custom items
It's possible to add your own items in combination with datasource items by adding them to the `Items` property.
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
payload...  
response...  

#### Forms
...

#### Hook
...


## Item overrides
...


## Hidden items
...


## Using a flexlist in a form
...


## Examples
...