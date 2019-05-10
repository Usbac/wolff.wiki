In PHP, using functions related to strings is quite common, that's why Wolff includes a class with some functions related to strings which can be useful.

Just remember to `use Utilities\Str`.

## Sanitize

Sanitize strings is an important thing to do.

So the String class have some functions related to it.

Sanitizing an URL:

```php
$url = Str::sanitizeURL($url);
//The function will return the $url variable sanitized
```

Exactly the same can be applied with the `sanitizeEmail`, `sanitizeInt`, `sanitizeFloat` and `sanitizePath` functions.

## Others

### Contains

Returns true if a string contains a substring.

```php
Str::contains('Lorem ipsum dolor sit amet', 'sit');
//Returns true
```

### startsWith

Returns true if a string starts with a substring.

```php
Str::startsWith('Lorem ipsum dolor sit amet', 'Lorem');
//Returns true
```

### endsWith

Returns true if a string ends with a substring.

```php
Str::endsWith('Lorem ipsum dolor sit amet', 'amet');
//Returns true
```

### Remove

Removes all the ocurrences of a subtring in a string.

The first parameter is the original string, the second is the substring to remove.

```php
Str::remove('Lorem ipsum dolor sit amet', 'sit');
//Returns 'Lorem ipsum dolor  amet'
```

### After

Returns everything after the specified substring.

The first parameter is the original string, the second is the substring that will cut it.

```php
Str::after('Lorem ipsum dolor sit amet', 'dolor');
//Returns ' sit amet'
```

### Before

Returns everything before the specified substring.

The first parameter is the original string, the second is the substring that will cut it.

```php
Str::before('Lorem ipsum dolor sit amet', 'dolor');
//Returns 'Lorem ipsum '
```

### pathToNamespace

Turns a directory path into a namespace path, it replaces slashes by backslashes.

```php
pathToNamespace('sub/home');
//Returns sub\home
```

### namespaceToPath

Turns a namespace path into a directory path, it replaces backslashes by slashes.

```php
pathToNamespace('sub\home');
//Returns sub/home
```
