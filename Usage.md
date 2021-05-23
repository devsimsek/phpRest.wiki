## Usage example

First you need to configure your application. Please look at
our [tutorials](https://github.com/devsimsek/phpRest/wiki/Tutorial-%231-Configuration).

Then create a handler file at app/handlers directory.

example handler file:

```php
<?php
set_header(200);
echo json_encode(array(
    "message" => "Hello World!"
), JSON_UNESCAPED_UNICODE);
```

save it and run phpRestCLI by ```./bin/phpRest serve -d . -p 8001```

For more examples and usage, please refer to the [Tutorials](https://github.com/devsimsek/phpRest/wiki/Tutorial-%231-Configuration).