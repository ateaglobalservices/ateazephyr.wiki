Category tree administration is part of the administration views and can be found in the administration menu.

The api specification can be found here https://github.com/ateaglobalservices/ateazephyr/wiki/Category-tree-api

![Admin menu](assets/categorytree-adminmenu.jpg)  
![wiki](wiki/assets/categorytree-adminmenu.jpg)
![test](https://raw.github.com/wiki/ateaglobalservices/ateazephyr/assets/categorytree-adminmenu.jpg)

> Note that this menu option is only available if you have the permission: Platform.CategoryTree

* [Listing available category trees](#Listing-available-category-trees)
* [Create new category tree](#Create-new-category-tree)
* [Copy an existing category tree](#Copy-an-existing-category-tree)
* [Edit a category tree](#Edit-a-category-tree)
* [Removing a category tree](#Removing-a-category-tree)




# Listing available category trees
<img src="assets/categorytree-adminlist-grid.jpg" />  
This view will list all available category trees, you can choose to display either custom or standard category trees.

> Note that no auth queries will be evaluated in this view.

**Custom**  
Displays the category trees that has been created in your tenant, these are stored in your tenant specific database.

**Standard**  
Displays the category trees from your tenants active modules, if no categories are found then your tenant don't have any active module that contains any category trees.





# Create new category tree
When creating a new category tree you have to specify a name and the tree has to contains atleast one category, if you forget to to do this you will not be able to submit the request and some error messages will be shown on the summary page.

<img src="assets/categorytree-adminedit-errors.jpg" />  
Clicking on the error messages will take you to the place what is invalid.

**Specify name**  
To edit the category tree (not the child categories) you need to click the `Edit` -> `Settings` buttons, this will open up a sidepanel where you can specify namn, description and auth query for the category tree.
<img src="assets/categorytree-adminedit-settings.jpg" />  

**Add categories**  
Simply click the `Add category` button on the left side to add categories to the category tree, you can then click the quick buttons to the right of each category to add child categories, edit or remove.
<img src="assets/categorytree-adminedit-categories.jpg" />  


> Note that when creating a new category tree it will allways be stored as a custom category tree.




# Copy an existing category tree
To copy an existing category tree you need to find the category in the list view and then click on the context menu to see the `Copy` option.  
<img src="assets/categorytree-adminlist-contextmenu.jpg" />  

This will take you to the details view where you can make any changes you want and then save as a new custom category tree.




# Edit a category tree
To make changes to a category tree you can simply click the the category in the list view or you can use the context menu and click `Edit`.
<img src="assets/categorytree-adminlist-contextmenu.jpg" />  

This will take you to the details view where you can make any changes you want and then save the category tree.




# Removing a category tree
To remove a category tree you need to find the category in the list view and click the context menu and click `Remove`.
<img src="assets/categorytree-adminlist-contextmenu.jpg" />  

This will take you to the remove view that displays a summary of the category tree that will be removed, simply click submit to complete the request.
<img src="assets/categorytree-adminremove.jpg" />  