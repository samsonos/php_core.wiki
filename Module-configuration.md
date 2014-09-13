#Configuring external modules

SamsonPHP configuration system is based on regular php classes, the only limitation is that this class must extend ```\samson\core\Config``` class.

##Naming conventions
All configuration classes must end with reserved keyword ```Config```, files without it would not be treated and readed by configuration system.

We follow COC([Convention over configuration](http://en.wikipedia.org/wiki/Convention_over_configuration)) principle, so class name(and file name also), should follow next structure:
```[module_identifier][development_stage] Config```

##How it works?
The logic of configuration is very simple, configuration system gathers all the public fields from configuration class and store them at static collection grouping them by web-application development stage. At the Core.started stage all loaded modules are being configured, system iterates throught all gather fields for module at current development stage and sets only mathing module public fields. 

> To make module field configurable you must make it public and specify it as public field in configuration class

For example we have module TestModule:
```php
class TestModule extends \samson\core\ExternalModule
{ 
   public $id = 'testmodule';
   public $myConfigurableField = 'test';
}

class TestModuleConfig extends \samson\core\Config
{
   public $myConfigurableField = 'NEWVALUE';
}
```

In the example above we have declared TestModule with configurable parameter ```$myConfigurableField``` with default value ```test```, and declared ALL web-application stages configuration and have setted this field to ```NEWVALUE```

###Using module configuration in web-application
As we said earlier we folow COC([Convention over configuration](http://en.wikipedia.org/wiki/Convention_over_configuration)) principle, so SamsonPHP core will automatically include all configuration files that are located in ```__SAMSON_CONFIG_PATH``` which is by default ```www/app/config/```(_In near future it will be changed for security reasons_). 

You can always change this path in your init script just by defining it before first composer autoloader is included:
```php
define('__SAMSON_CONFIG_PATH', '[your_path]');

/** Set new project structure vendor path */
define('__SAMSON_VENDOR_PATH', '../vendor/');

/** Load SamsonPHP framework */
require(__SAMSON_VENDOR_PATH.'/autoload.php');

s()->start('main');
```

Otherwise you can always include this configuration files by your own and they can be located anywhere(we do like this in SamsonCMS for example):
```php
/** Set new project structure vendor path */
define('__SAMSON_VENDOR_PATH', '../vendor/');

/** Load SamsonPHP framework */
require(__SAMSON_VENDOR_PATH.'/autoload.php');

require('[path_to_myConfig.php]');
require('[path_to_another_myConfig.php]');

s()->start('main');
```

> Custom configuration class includes must be located after composer autoloader is included, because they need ```\samson\core\Config``` class to work

###Develompent stages
We have next available development stages that covers 99% of use cases in web-applications:
* ```CONFIG_ALL``` - Generic configuration for all web-application development stages
* ```CONFIG_DEV``` - Development web-application stage, usually your local environment
* ```CONFIG_TEST``` - Testing web-application stage, usually your local-prod environment or external server for testing
* ```CONFIG_PROD``` - Production configuration, this version will be used on production server

For example if we have SamsonPHP ActiveRecord module, the ALL configuration class must be:
```ActiveRecordConfig ```, if no other configuration for this module would be available, this one will
be used in all web-application development stages.

Usually it enought to have only two configurations for modules:
* ```ActiveRecordConfig ``` - For local/testing environment
* ```ActiveRecordProdConfig ``` - For production server

###Direct configuration development stage specifing
For direct specifing for which web-application development stage is this module configuration you can also
use special field ```__type```

```php
class TestModuleConfig extends \samson\core\Config
{
   public $__type = CONFIG_PROD;
   public $myConfigurableField = 'PRODVALUE';
}
```

In example above we have declared TestModule configration for ```PRODUCTION``` web-application development stage with configurable field ```$myConfigurableField```

###Direct configuration of configuration class
For backward compatibility and some special cases we have provided special fields to configure your configuration class:
* ```__module``` - Module idenfier, this module will be configured from this class

```php
class MyModuleConfig extends \samson\core\Config
{
   public $__type = CONFIG_PROD;
   public $__module = 'TestModule';
   public $myConfigurableField = 'PRODVALUE';
}
```

In example above we have declared MyModuleConfig configration for module with identifier ```TestModule``` for ```PRODUCTION``` web-application development stage with configurable field ```$myConfigurableField```

##Loading external modules via configuration
In some use-cases, when you use external web-application, but want to add additional functionallity to it, you do not have access to web-application init script, for example creating additional modules to [SamsonCMS](http://samsoncms.com), you can load your modules using their configuration. To do this you must specify additional special parameter ```__path```, and it will be used by [SamsonPHP core](https://github.com/samsonos/php_core/wiki/) at Core.started stage and your modules would be loaded to a web-application.