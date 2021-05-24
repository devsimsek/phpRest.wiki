Okay lets create our files.

Locate app/handlers directory. Create
* article.php
* articles.php
* create.php
* delete.php

Files in this directory.

## 2.1 Test Configuration And Files
Let's test our configuration and files. Open app/handlers/index.php file.
Paste these lines into app/handlers/index.php file;
```php
<?php

function test_installation($log = false)
{
    $directory = $_SERVER['DOCUMENT_ROOT'] . "/app/handlers/";
    $files = array(
        "article.php",
        "articles.php",
        "create.php",
        "delete.php"
    );

    if ($log) {
        echo "Test Results; <br>";
    }
    $failed = false;
    $fail_files = array();

    foreach ($files as $file) {
        if (file_exists($directory . $file)) {
            if ($log) {
                echo("Pass: " . $file . "<br>");
            }
        } else {
            $failed = true;
            array_push($fail_files, $file);
            $log = true; // Log into server if files are not created.
            if ($log) {
                echo("Failed: " . $file . "<br>");
            }
        }
    }

    if ($failed) {
        foreach ($fail_files as $ffile) {
            $file = fopen($directory . $ffile, "w") or die("Unable to open file!");
            $txt = "<?php\n";
            fwrite($file, $txt);
            fclose($file);
            if ($log) {
                print_r("Failed File: " . $ffile . " Created Successfully");
            }
        }
    }
}

test_installation();
set_header(200);
echo json_encode(array(
    "message" => "You Successfully Accessed phpRest " . PR_VER . "."
), JSON_UNESCAPED_UNICODE);
```

So lets start our server by typing ```sh ./bin/phpRest serve``` in our shell.
Open your browser and locate http://localhost:8100/ address.
If your files are created successfully you should see ```{"message":"You Successfully Accessed phpRest v1.5.2."}``` on your browser.
Of not our script will create all required files for you.
See you in the next tutorial 👋