<h2>How to create route?</h2>

Open index.php and locate 84. line. You should see something like this;
```
<?php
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

Lets add a new array here as given in example;
```php
<?php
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
    ),
    array(
        "path" => "/hello_world", // The Path That Client Will Reach
        "handler" => "hello_world", // The Handler That Will Handles Request
        "variables" => null // You can assign variables to handlers from here
    )
);
```

So how to accept only post, delete and put methods?
```php
<?php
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
    ),
    array(
        "path" => "/hello_world", // The Path That Client Will Reach
        "handler" => "hello_world", // The Handler That Will Handles Request
        "method" => "post", // The Method That Server Will Only Accept
        "variables" => null // You can assign variables to handlers from here
    )
);
```