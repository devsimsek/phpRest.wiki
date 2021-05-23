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