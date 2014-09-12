#Configuring external modules

SamsonPHP configuration system is based on regular php classes, the only limitation is that this class must extend ```\samson\core\Config``` class.

##Configuration class structure
All configuration classes must end with reserved keyword ```Config```, files without it would not be treated and readed by configuration system.

We follow COC([Convention over configuration](http://en.wikipedia.org/wiki/Convention_over_configuration)) principle, so class name(and file name also), should follow next structure:
```[module_identifier][development_stage] Config```

### Develompent stages
We have next available development stages that covers 99% of use cases in web-applications:
* ```CONFIG_ALL``` - Generic configuration for all web-application development stages
* ```CONFIG_DEV``` - Development web-application stage, usually your local environment
* ```CONFIG_TEST``` - Testing web-application stage, usually your local-prod environment or external server for testing
* ```CONFIG_PROD``` - Production configuration, this version will be used on production server

For example if we have SamsonPHP ActiveRecord module, the ALL configuration class must be:
```ActiveRecordConfig s```