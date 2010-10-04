In this plugin are two custom route classes. Both classes are in the same file, so installation for both classes is the same:

1. Add the plugin as a submodule to your repository or clone this to your plugins directory.
2. Import the file into your APP/config/routes.php:
```php5
<?php
    App::import('Lib', 'RouteEnhancements.RouteClasses');
?>
```
3. Now use one of the route classes in your route with the 'routeClass' option. Examples can be found in the usage pages.