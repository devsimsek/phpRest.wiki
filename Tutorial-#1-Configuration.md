### Welcome to phpRest's official tutorial page.

In this tutorial we will create a simple restful json api.

In order to create our first handler we need to configure our project. Let's open index.php to start.

We will use built-in helper to create our rest api. In order to include that we need to locate 61. line of index.php file.

You should see some line like this;
```php
$helpers = array();
```

You can simply add your helper name here like this;
```php
$helpers = array("general");
```

Lets include database and uri libraries to our project too. Locate 69. line of the index.php. You should see some code like this;
```php
$libraries = array();
```
Change this line to;
```php
$libraries = array("Uri", "Database");
```

Now we can create our routing structure. Locate 84. line of index.php. You should see some line like this
```php
$routing = array(
    array(
        "path" => "/",
        "handler" => "index",
        "variables" => null
    ),
    array(
        "path" => "/version",
        "handler" => "version",
        "variables" => null
    )
);
```

Lets add our structure here;
```php
$routing = array(
    array(
        "path" => "/",
        "handler" => "index",
        "variables" => null
    ),
    // Return All Articles In The Database
    array(
        "path" => "/articles",
        "handler" => "articles",
        "variables" => null
    ),
    // Create New Article With Post Request By Id
    array(
        "path" => "/article",
        "handler" => "create",
        "method" => "post",
        "variables" => null
    ),
    // Delete Article With Delete Request By Id
    array(
        "path" => "/article/.*",
        "handler" => "delete",
        "method" => "delete",
        "variables" => null
    ),
    // Return Single Article By Id
    array(
        "path" => "/article/.*",
        "handler" => "article",
        "variables" => null
    ),
    array(
        "path" => "/version",
        "handler" => "version",
        "variables" => array(
            "version" => "v1.0"
        )
    )
);
```

Thats it now we can create our handlers. Soon we will publish 2. tutorial.