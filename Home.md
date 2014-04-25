#SamsonPHP Framework

SamsonPHP uses convention-over-configuration(COC) principle. Application bootstrap has defined catalog structure: 
* app - Default application folder
 * controller - Folder for storing local modules controllers files
 * model - Folder for storing local modules model files
 * view - Folder for storing local modules views files
* css
* js
* img

##URL routing
Creating route is very simple, for example lets create a Contacts page, we want this page to be accessible by URL:
 > /contacts

first of all we must create a local module controller file, you should create it in folder
 > app/controller 

in terms of SamsonPHP, creating this file will create *local module "Contacts"* who's contoller *actions* will be defined in **app/controller/contacts.php** file. 
There are next possible actions:
 * default GET controller, accessible by GET **/contacts** ```php function contacts(){} ```
 * default controller action, accessible by **/contacts/map** ```php function contacts_map(){} ```
 * universal controller action, accessible by **/contacts/map** ```php function contacts__HANDLER([map]){} ```
 * default POST controller, accessible by POST to **/contacts** ```php function contacts__POST(){} ```

If you want to pass any parameters to controllers, they must be specified splitted by ```/``` sign, for example: ```/contacts/location/usa/la``` will be passed to controller action ```php function contacts_location($country = [usa], $state = [la])```.

### Universal controller
If you called not defined controller action ```/contacts/zombie/zombieparameter```, this action call can be handled by **universal controller** ```php function contacts__HANDLER($param1 = [zombie], $param2 = [zombieparameter])```

