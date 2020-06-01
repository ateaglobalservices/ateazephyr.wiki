Description of category tree and what is is suppose to be used for..

> Category trees uses the [standard and custom data](/ateaglobalservices/ateazephyr/wiki/Standard-and-custom-data) concept.

* [List category trees](#list-category-trees)
* [Load specific category tree](#load-specific-category-tree)
* [Update category tree](#update-category-tree)
* [Create new category tree](#create-new-category-tree)
* [Delete category tree](#delete-category-tree)





# List category trees
Loads available category trees, will include both standard and custom category trees if not specified otherwise.

> If a custom category tree has the same name as a standard category tree, then the custom  will override the standard.

**Required permissions**
```
Platform.CategoryTree
```


**Http request**
```
GET /api/categorytree
```


**Optional query parameters**  
|Name|Description|
|-|-|
|excludeStandard|Excludes data from standard platform and active modules|
|excludeCustom|Excludes custom data stored in database|
|skipAuthQueries|Skip evaluating auth queries on category trees|
|name|Only includes category trees whos name matches the value, wildcard patterns: start*, \*contains\* or *end|


**Request headers**
|Header|Value|
|-|-|
|Authorization|Bearer {token}|


**Response**  
Return list of category tree objects with a status code `200 Ok`.
```
[
    {
        "": ""
    }
]
```


**Examples**

1. Load all available category trees that begins with ABC
   ```
   GET https://ateazephyr.com/api/categorytree?name=ABC*
   ```

2. Only load custom category trees stored in database
   ```
   GET https://ateazephyr.com/api/categorytree?excludeStandard
   ```

3. Skips evaluating auth queries
   ```
   GET https://ateazephyr.com/api/categorytree?skipAuthQueries
   ```




# Load specific category tree
Loads category tree with specified id, will use both standard and custom category trees if not specified otherwise.

> If a custom category tree has the same name as a standard category tree, then the custom  will override the standard.

**Required permissions**
```
Platform.CategoryTree
```


**Http request**
```
GET /api/categorytree/{id}
```


**Optional query parameters**  
|Name|Description|
|-|-|
|excludeStandard|Excludes data from standard platform and active modules|
|excludeCustom|Excludes custom data stored in database|
|skipAuthQueries|Skip evaluating auth queries on category trees|


**Request headers**
|Header|Value|
|-|-|
|Authorization|Bearer {token}|


**Response**  
If successful, returns category tree object with a status code `200 Ok`.  
If no category tree is found, returns status code `404 NotFound`.  
If found but auth query failed to evaluate, returns status code `403 Forbidden`.  
```
{
    "": ""
}
```


**Examples**

1. Load category tree
   ```
   GET https://ateazephyr.com/api/categorytree/00000000-0000-0000-0000-000000000000
   ```

2. Load category tree but skip evaluating auth query
   ```
   GET https://ateazephyr.com/api/categorytree/00000000-0000-0000-0000-000000000000?skipAuthQuery
   ```




# Update category tree
Updates specified category tree with partial changes.  
* Loads the category tree
* Applies the partial changes
* Saves as custom category tree

> It's not possible to change a standard category tree, but it's possible to save a standard as a custom and therefore overriding the standard category tree.


**Required permissions**
```
Platform.CategoryTree
```


**Http request**
```
PUT /api/categorytree/{id}
```


**Request headers**
|Header|Value|
|-|-|
|Authorization|Bearer {token}|
|Content-Type|application/json|


**Request body**  
Only include the properties that you want to change, should be a json object.

|Property|Description|
|-|-|
|name|Changes the default name uses when no name translation is available|
|...|...|


**Response**  
If successful, returns status code `200 Ok`.  
If no category tree is found, returns status code `404 NotFound`.  


**Examples**

```
PUT https://ateazephyr.com/api/categorytree/00000000-0000-0000-0000-000000000000
{
    "name": "New name!"
}
```




# Create new category tree
Creates a new custom category tree.


**Required permissions**
```
Platform.CategoryTree
```


**Http request**
```
POST /api/categorytree
```


**Request headers**
|Header|Value|
|-|-|
|Authorization|Bearer {token}|
|Content-Type|application/json|


**Request body**  
Body should be a json object.

|Property|Description|
|-|-|
|name|Changes the default name uses when no name translation is available|
|nameTranslation|[optional] ...|
|description|...|
|descriptionTranslation|[optional] ...|
|...|...|


**Response**  
If successful, returns status code `200 Ok`.  


**Examples**

```
POST https://ateazephyr.com/api/categorytree
{
    "name": "New category"
}
```




# Delete category tree
Deletes a custom category tree.


**Required permissions**
```
Platform.CategoryTree
```


**Http request**
```
DELETE /api/categorytree/{id}
```


**Request headers**
|Header|Value|
|-|-|
|Authorization|Bearer {token}|


**Response**  
If successful, returns status code `200 Ok`.  
If no category tree is found, returns status code `404 NotFound`.  


**Examples**

```
DELETE https://ateazephyr.com/api/categorytree/00000000-0000-0000-0000-000000000000
```