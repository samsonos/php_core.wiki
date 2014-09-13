#Generic project structure

Default project structure:
* ```/contrib/``` - Folder where bash scripts is located
* ```/tests/``` - Tests
* ```/www/``` - Web-server public folder
* ```/src/``` - Web-application code folder
* ```/vendor/``` - Composer vendors folder
* ```.gitignore``` - [.gitignore](https://help.github.com/articles/ignoring-files)
* ```.travis.yml``` - [Travis-CI](https://travis-ci.org/) configuration for testing
* ```phpunit.php``` - [PHPUnit](https://phpunit.de/) bootstrap file
* ```phpunit.xml``` - PHPUnit configuration file
* ```composer.json``` - [Composer](https://getcomposer.org/) configuration file - all project dependencies

##Web server folder ```/www/```
This is the main path which will be accessible by your web-server, in should follow this structure:
* ```app``` - Web-application code
* ```img``` - Images root
* ```css``` - CSS root
* ```js``` - JavaScript root
* ```.htaccess``` - Server configuration, if you use Apache
* ```index.php``` - Web-application init script
* ```favico.ico``` - Web-application small browser image

###Application folder ```/www/app/```
This folder is generic application path for creating simple web-applications and has following structure:
* ```controller``` - Module controllers 
* ```model``` - Module models 
* ```view``` - Module views

If you want to quickly create SamsonPHP project with latest structure you can use [SamsonPHP/Application template](https://github.com/samsonos/htmlapp), it the point to start

