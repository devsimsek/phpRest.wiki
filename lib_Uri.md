<h2>Library Info</h2>
Name:        smskSoft Uri Library
<br>
Description: Copyright smskSoft, mtnsmsk, devsimsek, Metin Şimşek.
<br>
Package:     smskSoft-phpLibs
<br>
Subpackage:  Uri
<br>
File:        Uri.php
<br>
Version:     v1.0
<br>
Author:      <a href="https://github.com/devsimsek">@devsimsek</a>
<br>
Copyright:   Copyright (c) 2021, smskSoft, mtnsmsk
<br>
License:     https://opensource.org/licenses/MIT	MIT License
<br>
Link:        No External Link Specified
<br>
Since:       Version 1.0

## Library Registration Info;
```json
{
    "class_name": "Uri",
    "require_arguments": false
}
```

### Functions

## base_url
> Returns The Url Of The Site. <br>
> Param string or null $path <br>
> Return string
```php
        public function base_url(string $path = null): string
        {
            if (isset($_SERVER['HTTPS'])) {
                $protocol = ($_SERVER['HTTPS'] && $_SERVER['HTTPS'] != "off") ? "https" : "http";
            } else {
                $protocol = 'http';
            }
            if ($path !== null) {
                return $protocol . "://" . $_SERVER['HTTP_HOST'] . "/" . $path;
            } else {
                return $protocol . "://" . $_SERVER['HTTP_HOST'] . "/";
            }
        }
```

## current_url
> Returns Active Url. <br>
> Param false $atRoot <br>
> Param false $atCore <br>
> Param false $parse <br>
> Return array or false or int or string or null
```php
        public function current_url($atRoot = false, $atCore = false, $parse = false): mixed
        {
            if (isset($_SERVER['HTTP_HOST'])) {
                $http = isset($_SERVER['HTTPS']) && strtolower($_SERVER['HTTPS']) !== 'off' ? 'https' : 'http';
                $hostname = $_SERVER['HTTP_HOST'];
                $dir = str_replace(basename($_SERVER['SCRIPT_NAME']), '', $_SERVER['SCRIPT_NAME']);

                $core = preg_split('@/@', str_replace($_SERVER['DOCUMENT_ROOT'], '', realpath(dirname(__FILE__))), NULL, PREG_SPLIT_NO_EMPTY);
                $core = $core[0];

                $tmplt = $atRoot ? ($atCore ? "%s://%s/%s/" : "%s://%s/") : ($atCore ? "%s://%s/%s/" : "%s://%s%s");
                $end = $atRoot ? ($atCore ? $core : $hostname) : ($atCore ? $core : $dir);
                $curr_url = sprintf($tmplt, $http, $hostname, $end);
            } else $curr_url = 'http://localhost/';

            if ($parse) {
                $curr_url = parse_url($curr_url);
                if (isset($curr_url['path'])) if ($curr_url['path'] == '/') $curr_url['path'] = '';
            }

            return $curr_url;
        }
```

## segment
> Returns the segment of desired url. <br>
> Param string $url <br>
> Return array
```php
        public function segment(string $url = null): array
        {
            if ($url == null) {
                $uri_path = parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH);
                $uri_segments = explode('/', $uri_path);
            } else {
                $uri_path = parse_url($url, PHP_URL_PATH);
                $uri_segments = explode('/', $uri_path);
            }
            unset($uri_segments[0]); // Removing First Element Due To Its Blank
            return $uri_segments;
        }
```

## arr2uri
> Array To Url. <br>
> Creates url from arrays <br>
> Param array $array <br>
> Param string or null $url <br>
> Return string
```php
        public function arr2uri(array $array = array(), string $url = null): string
        {
            if ($url !== null) {
                $return = $url . "?" . http_build_query($array);
            } else {
                $return = $this->base_url() . "?" . http_build_query($array);
            }
            return $return;
        }
```