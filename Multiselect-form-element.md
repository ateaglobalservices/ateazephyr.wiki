Below you will find a short description of how to work with the new element, Multiselect.
* [Form editor](#Form-editor)
* [Element options](#Element-options)
* [Datasource](#Datasource)
* [Input](#Input)
* [Output](#Output)
* [Result handling](#Result-handling)
## Form editor
```
Add the new element by dragging it from element list and dropping into to the form step in which it should be placed. 
```
## Element options
```
The following element options are available to the new members element:
•	Datasourcehooks.
•	Required
•	Hidden
•	Hide in summary

Datasource
* A list of possible datasources, more on how to design one further down, for the element. Select from all available hooks.
Required
* As standard
Hidden
* As standard
Hide in summary
* As standard
```

## Datasource
```
The datasource description is written assuming the desired datasource is a hook running a PowerShell script, either in the platform or on-premise.
```
## Input
```
The following are the properties of the input to the datasource:
•	Locale
•	SearchText
•	Take
•	Skip

Locale
* The language code of the user’s current active language.

SearchText
* Is the text to filter the search.

Take
* The number of new items the element wants to load.
Skip
* The number of items the element wants to skip.
```
## Output
```
The output from the datasource needs to be a JSON serialized object with the following propertie:
- items

Items 
List of items with the following properties:
•	id: A unique identifier. (Value is mandatory)
•	icon: An refrence to a https://fontawesome.com/icons Icon ex. 'fa fal-bat'. (Optional)
•	name: The items name. (Value is mandatory)
```
## Result handling
```
The result from a Multiselect element is a JSON serialized data object with the selected items. The result has the same properties as the ones in the Items property described in the Datasource section.
```

## Json hook input example
```
[
    {
        "Results": [
            {
                "items": [
                    {
                        "id": 1000,
                        "name": "Användare0"
                    },
                    {
                        "id": 1001,
                        "name": "Användare1"
                    },
                    {
                        "id": 1002,
                        "name": "Användare2"
                    },
                    {
                        "id": 1003,
                        "name": "Användare3"
                    },
                    {
                        "id": 1004,
                        "name": "Användare4"
                    },
                    {
                        "id": 1005,
                        "name": "Användare5"
                    },
                    {
                        "icon": "",
                        "name": "Användare6",
                        "id": 1006
                    },
                    {
                        "icon": "far fa-hood-cloak",
                        "name": "Användare7",
                        "id": 1007
                    },
                    {
                        "icon": "",
                        "name": "Användare8",
                        "id": 1008
                    },
                    {
                        "icon": "far fa-hand-holding-magic",
                        "name": "Användare9",
                        "id": 1009
                    }
                ]
            }
        ],
        "Errors": []
    }
]
```