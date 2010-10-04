The QueryStringParseRoute parses GET parameters. It can pass the parameters to your action or pass them as named parameters. They can be passed as a different name or ignored. You can even set conditions for the parameters, like you can with normal named elements in routes. Great when dealing with legacy urls. **Full examples are at the bottom.**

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
    Router::connect(
        '/page.php',
        array(
            'controller' => 'pages',
            'action' => ':doaction'
        ), 
        array(
            'pass' => array('id')
        )
    );
?>
```

### GET routing with a GET parameter condition

**Url**: /page.php?doaction=edit&id=5

**To**: /pages/edit/5

```php5
<?php
    Router::connect(
        '/page.php',
        array(
            'controller' => 'pages',
            'action' => ':doaction'
        ), 
        array(
            'doaction' => 'show|edit',
            'pass' => array('id')
        )
    );
?>
```