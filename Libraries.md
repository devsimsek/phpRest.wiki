## How To Include Libraries?

To include libraries on our phpRest application open the index.php file.

Navigate to $libraries (default installation at 69th line of the code) array.

Add your array's file name here as shown bellow.
```php
$libraries = array(
    "Uri"
);
```

Or if you have a autoloader file in your libraries directory you can load it with this example;
```php
$libraries = array(
   array("file" => "autoload", "dir" => "exampleLib");
);
```

## How to develop library?

Create a file at app/libraries directory.

Use this example structure given below;
```php
<?php
if (!class_exists("Example")) {
    class Example
    {
       // Always At The Top
        public function register(): array
        {
            // Library Configuration For phpRest
            $class_name = "Example";
            $require_arguments = false;

            return array(
                "class_name" => $class_name,
                "require_arguments" => $require_arguments
            );
        }
    }
}
```

If you have __construct() function like bellow set require_arguments to true.
```php
    public function __construct($string arg1)
    {
        $this->arg1 = $arg1;
    }
```
If so you need to create class instance for this in handler file. For example;
```php
<?php
$example = new Example("arg1")
print_r($example);
```