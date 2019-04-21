Wolff pages are highly related to a controller which can call other views, libraries and languages.

## View

The views should be in the app/views folder with its name in lowercase and with html or php extension.

The views use the optional [template system](https://github.com/Usbac/Wolff/wiki/Template).

## Controller

The controllers files should be in the main/controllers folder with its name in lowercase and with php extension.

A home.php controller should look like this:

```php
namespace Controller;

class Home extends \Core\Controller {

    public function index() {

    }
}
```

A controller class must extend from \Core\Controller, have its namespace as its route, have a public index function, and the class name must be the same as the filename that contains the class.

The index function is called when loading the controller.

### Queries

You can run queries using the DB connection or the query builder [Easql](https://github.com/Usbac/Wolff/wiki/Query-builder).

First you need to use the `Core\DB` class, then you can make queries with the `run` method.

```php
DB::run('SELECT * FROM table');
```

You can prepare a query passing an array (or single variable) as the second parameter:

```php
DB::run('SELECT * FROM users WHERE id = ?', $id); 
```

_The methods shown above will return the query result as an associative array._

Get the result as a JSON instead of an array:

```php
DB::runJson('SELECT * FROM table'); 
```

Export the result to a csv file:

```php
DB::runCsv('filename', 'SELECT * FROM users'); 
```

Finally, a controller that makes a query should look like this:

```php
namespace Controller;

use Core\DB;

class Home extends \Core\Controller {

    public function index() {
        DB::run('SELECT * FROM table');
    }
}
```

## Language

A language must be in the app/languages/{languageOfChoice} folder and have a php extension, the language must have an associative array to return to the class calling it.

A home.php language should look like this:

```php
$data['title'] = 'Wolff';
$data['message'] = 'Hello world';
$data['album'] = 'Sleep Well Beast';
```

## Library

The libraries filese should be in the app/libraries folder with its name in lowercase and with php extension.

A home.php library should look like this:

```php
namespace Library;

class Home extends \Core\Library {

}
```

A library class must extend from \Core\Library, have its namespace as its route and the class name must be the same as the filename that contains the class.