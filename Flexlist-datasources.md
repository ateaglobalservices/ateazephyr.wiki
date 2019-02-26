Flexlists can be defined in modules or in the database.  
Possible to override parts of the flexlists from the modules by placing a document in the database with the same id, this is done by merging the module flexlist and the database flexlist.  
Both the results from the modules and the database are cached to maintain good performance.

## Document description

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

## Flexlist datasource types
Flexlists support different datasource types.

#### External
Loads the flexlist items from an external source via an http request.
url...  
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