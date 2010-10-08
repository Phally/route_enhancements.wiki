The QueryStringParseRoute parses GET parameters. It can pass the parameters to your action or pass them as named parameters. They can be passed as a different name or ignored. You can even set conditions for the parameters, like you can with normal named elements in routes.

**Great when dealing with legacy urls.**

When you are using this, you might consider using the [[RedirectRoute|Usage: RedirectRoute]] instead.

Some full examples are at the bottom.

## GET routing

You can route on GET parameters bij using a colon (:) followed by the name of the GET parameter. Example:

```php5
<?php
    // URL: /page.php?do=show&color=blue
    array('controller' => 'cars', 'action' => ':do');
?>
```

## Options

When using this route class, the GET parameters will automatically be converted to named parameters. You can add them to `'pass'` to make them pass to your action. Sometimes you want to map GET parameters to named parameters with different names. This can be done with the `'aliases'` key. It is also possible to ignore certain GET parameters by using the `'ignore'` key.

### Pass
Passing can be done with the following syntax, you can recognise this from the default cake behavior.
```php5
<?php
    // URL: /page.php?item=car&color=blue
    array('pass' => array('item', 'color'));
?>
```

### Aliases
To change the names on how GET parameters are passed to the named parameters you can use this syntax:
```php5
<?php
    // URL: /page.php?item=car&color=blue
    array('aliases' => array('item' => 'vehicle'));
?>
```

### Ignore
To ignore GET parameters you can use this syntax:
```php5
<?php
    // URL: /page.php?item=car&color=blue
    array('ignore' => array('item'));
?>
```

## Full examples

### Simple GET routing

**Url**: /page.php?doaction=show&id=5

**To**: /pages/show/5

```php5
<?php
    App::import('Lib', 'RouteEnhancements.RouteClasses');
    Router::connect(
        '/page.php',
        array(
            'controller' => 'pages',
            'action' => ':doaction'
        ), 
        array(
            'routeClass' => 'QueryStringParseRoute',
            'pass' => array('id')
        )
    );
?>
```

### Advanced temporary GET redirect

**Url**: /page.php?doaction=users.show&id=5

**To**: /users/show/5

```php5
<?php
    App::import('Lib', 'RouteEnhancements.RouteClasses');
    Router::connect(
        '/page.php',
        array(
            'controller' => ':doaction{/([a-z]+)\.[a-z]+/}',
            'action' => ':doaction{/[a-z]+\.([a-z]+)/}'
        ), 
        array(
            'routeClass' => 'RedirectRoute',
            'pass' => array('id'),
            'permanent' => false
        )
    );
?>
```

### GET routing with GET parameter conditions

**Url**: /page.php?doaction=edit&id=5

**To**: /pages/edit/5

```php5
<?php
    App::import('Lib', 'RouteEnhancements.RouteClasses');
    Router::connect(
        '/page.php',
        array(
            'controller' => 'pages',
            'action' => ':doaction'
        ), 
        array(
            'routeClass' => 'QueryStringParseRoute',
            'doaction' => 'show|edit',
            'id' => '[0-9]+',
            'pass' => array('id')
        )
    );
?>
```

### GET parameters as named parameters

**Url**: /page.php?doaction=index&id=5&page=3

**To**: /pages/index/5/page:3

```php5
<?php
    App::import('Lib', 'RouteEnhancements.RouteClasses');
    Router::connect(
        '/page.php',
        array(
            'controller' => 'pages',
            'action' => 'index'
        ),
        array(
            'routeClass' => 'QueryStringParseRoute',
            'pass' => array('id'),
            'ignore' => array('doaction')
        )
    );
?>
```

### GET parameters as aliased named parameters

**Url**: /page.php?doaction=index&id=5&page=3

**To**: /pages/index/5/pagenumber:3

```php5
<?php
    App::import('Lib', 'RouteEnhancements.RouteClasses');
    Router::connect(
        '/page.php',
        array(
            'controller' => 'pages',
            'action' => 'index'
        ), 
        array(
            'routeClass' => 'QueryStringParseRoute',
            'pass' => array('id'),
            'aliases' => array('page' => 'pagenumber'),
            'ignore' => array('doaction')
        )
    );
?>
```