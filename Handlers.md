## How does handlers work?

Handlers are simple php files which in app/handlers directory.

It is simple as the given example below this line;
```php
<?php
set_header(200);
echo json_encode(array(
    "message" => "Hello World!"
), JSON_UNESCAPED_UNICODE);
```