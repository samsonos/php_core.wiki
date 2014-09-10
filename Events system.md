#SamsonPHP Events system
We have build unique and very simple approach to make our modules and classes very loosely coupled by creating event-driven logic. All core module code is build using this approach which gives unlimited abilities in extending its functionality and adding supeior features to it. This approach is build with programming pattern Observer in mind, but has a little bit different approach.

We have created one simple static class to provide all this awesome features in SamsonPHP, called ```\samson\core\Event```. This class has two main simple static functions:
* ```fire($id, $params, $signal = false)```
* ```subscribe($id, $params)```

## Event - Subscribe() 
This method is used to register listener for a specific event identifier, there is no actual validation or checking if this identifier will ever be fired somewhere, we actually do not know, but we hope, and our hopes
would be fulfilled, as we can read module documentation and subscribe only for existing events. This is done
so because we cannot guarantee what events will actually fire because code can be loaded in different order(thanks to autoloading) and sucbcribe() can be called much earlier then event declaration possibly be, so we have decided and putted this responsibility on developers shoulders and only they must think of what event they subscribe on.

Method declaration: ```public static function subscribe($key, $handler, $params = array())``` 
* ```$key``` - This unique event identifier, read module documentation to find out which events and when will be fired.
* ```$handler``` - Callback, can be simple string ```callme``` if this is just a function or ```array($obj, '[method_name]')``` or ```array('[classs_name]', '[method_name]') for static methods.
* ```$params``` - Collection of additional data that is needed when the event handler will be excuted, this array will be passed ass callback arguments.

## Event - Fire() 
This method is used to tell all other listeners(modules, classes)