* [Load product catalog](#load-product-catalog)
* [Import product catalog](#import-product-catalog)




# Load product catalog
Loads all specified product catalogs from Atea AXM api.  

The main purpous for this route is validate or troubleshoot issues that has occured via the import process.  


**Http request**
```
GET /api/atea/productcatalog
```


**Request headers**
|Header|Value|
|-|-|
|Authorization|Bearer {token}|


**Response**  
If successful, returns array of product catalog objects with a status code `200 Ok`.  


**Response body**  
```
[
    {
        "CatalogHead": {
            "CatalogId": "",
            "CustomerId": "",
            "UpdatedDate": "",
            "UpdatedTime": "",
            "Currency": {
                "CurrencyCoded": "",
                "CurrencyCodedOther": null
            },
            "UnspscVersion": ""
        },
        "CatalogLines": [
            {
                "RowNumber": "",
                "AssortmentLabel": "",
                "AssortmentId": "",
                "ProductId": "",
                "ProductNumber": "",
                "ProductLabel": "",
                "CustomerProductLabel": "",
                "ProductDescription": "",
                "QuantityAvailable": "",
                "UnitPrice": 0,
                "UnspscCode": "",
                "UnspscDescription": "",
                "ParentCategoryCode": "",
                "SubCategoryCode": "",
                "CategoryLabel": "",
                "ManufacturerId": "",
                "ManufacturerLabel": "",
                "ProductImageUrl": "",
                "ProductSpecification": "",
                "ProductSearchAlias": "",
                "ProductIsCampaign": ""
            }
        ]
    }
]
```




# Import product catalog
Loads all specified product catalogs from AXM api and saves them as cartlists.


**Http request**
```
GET /api/atea/productcatalog/import
```


**Request headers**
|Header|Value|
|-|-|
|Authorization|Bearer {token}|


**Response**  
If successful, returns status code `204 NoContent`.  