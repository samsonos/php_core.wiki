#SamsonPHP Framework

SamsonPHP uses convention-over-configuration(COC) principle. Application bootstrap has defined catalog structure: 
* ```/app``` Default application folder
 * ```/controller``` Folder for storing local modules controllers files
 * ```/model``` Folder for storing local modules model files
 * ```/view``` Folder for storing local modules views files
* ```/css``` Folder for CSS/LESS files
* ```/js``` Folder fo Javascript files
* ```/img``` Folder for images

##URL routing
Creating route is very simple, for example lets create a Contacts page, we want this page to be accessible by URL ```/contacts```. First of all we must create a local module controller file whitch should be located in ```app/controller``` folder. The name of this file will define SamsonPHP local module name. So we must create a new "Contacts" SamsonPHP local module controller file ```app/controller/contacts.php```

This is all available routes supported by contoller:

| URL                     | Description               | PHP Function                                  |
| ----------------------- | ------------------------- | --------------------------------------------- | 
| ```GET /contacts```     | default GET controller    | ```php function contacts()```               |
| ```POST /contacts```    | default POST controller   | ```php function contacts__POST()```         |
| ```PUT /contacts```     | default PUT controller    | ```php function contacts__PUT()```          |
| ```UPDATE /contacts```  | default UPDATE controller | ```php function contacts__UPDATE()```       |
| ```DELETE /contacts```  | default DELETE controller | ```php function contacts__DELETE()```       |
| ```GET /contacts/[action]``` | default controller action | ```php function contacts_[action]()```           |
| ```GET /contacts/[parameter]``` | universal controller      | ```php function contacts__HANDLER([parameter])``` |


If you want to pass any parameters to controllers, they must be specified splitted by ```/``` sign, for example: ```/contacts/location/usa/la``` will be passed to controller action ```php function contacts_location($country = [usa], $state = [la])```.

 > Controller file is consider valid only if it has at least one correctly defined controller function or controller action function, otherwise this file is ignored.

### Universal controller
If you called not defined controller action ```/contacts/zombie/zombieparameter```, this action call can be handled by **universal controller** 

```php function contacts__HANDLER($param1 = [zombie], $param2 = [zombieparameter])```. 

Universal controller can also handle default GET controller ```GET /contacts``` request as well.

> If you want to handle 2nd URL argument as parameter, you should define **universal controller** and handle it in its body.
 

