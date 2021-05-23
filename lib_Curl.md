<h2>Library Info</h2>
Name:        smskSoft Curl Library
<br>
Description: Copyright smskSoft, mtnsmsk, devsimsek, Metin Şimşek.
<br>
Package:     smskSoft-phpLibs
<br>
Subpackage:  Curl
<br>
File:        Curl.php
<br>
Version:     v1.0
<br>
Author:      devsimsek
<br>
Copyright:   Copyright (c) 2021, smskSoft, mtnsmsk
<br>
License:     https://opensource.org/licenses/MIT MIT License
<br>
Link:        No External Link Specified
<br>
Since:       Version 1.0


## Library Registration Info;
```json
{
    "class_name": "Curl",
    "require_arguments": true
}
```

### Functions

## Construct
```php
        /**
         * @param string $url Request URL
         * @param array $options cURL options
         */
        public function __construct($url, array $options = [])
        {
            $this->url = $url;
            $this->options = $options;
        }
```

## Invoke
```php
    /**
     * Get the response
     * @return string
     * @throws \RuntimeException On cURL error
     */
    public function __invoke(array $post)
    {
        $ch = \curl_init($this->url);

        foreach ($this->options as $key => $val) {
            \curl_setopt($ch, $key, $val);
        }

        \curl_setopt($ch, \CURLOPT_RETURNTRANSFER, true);
        \curl_setopt($ch, \CURLOPT_POSTFIELDS, $post);

        $response = \curl_exec($ch);
        $error = \curl_error($ch);
        $errno = \curl_errno($ch);

        if (\is_resource($ch)) {
            \curl_close($ch);
        }

        if (0 !== $errno) {
            throw new \RuntimeException($error, $errno);
        }

        return $response;
    }
```