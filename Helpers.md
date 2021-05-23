## What is helpers?

Helpers are simple ways to add global functions. They are simple to load and use.

## How to load a helper?

Open index.php and rotate to 61 line of the code.
You should see some line like bellow;
```php
    $helpers = array();
```
Add your helpers by their name. If you want you can use _h.php suffix. If so don't include suffix while loading the helper.

Example;
```php
    $helpers = array(
        "example"
    );
```

## How to create helper?

Rotate to app/helpers directory and create a file with _h.php suffix. We will use example_h.php for the name.

Use this template to avoid errors;
```php
<?php
    if (!function_exists("hello_world")) {
        function hello_world()
        {
            print_r("hello world!");
            die();
        }
    }
```

<h2>How to use helper functions?</h2>

You can use these helper functions in your handlers.
You just need to load your helpers first.
For example (app/handlers/index.php);
```php
<?php
    set_header(200); // Load general helper to use this function
    echo json_encode(array(
        "message" => hello_world()
    ), JSON_UNESCAPED_UNICODE);
```

Simple like this :)