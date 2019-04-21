Wolff uses the MVC pattern with extra elements like a Language and Library system.

## Model

The models should be in the app/models folder with its name in lowercase and with php extension.

A home.php model should look like this:


```php
namespace Model;

class Home extends \Core\Model {

    public function index() {

    }
}
```

A model class must extend from \Core\Model, have its namespace as its route, have a public index function, and the class name must be the same as the filename that contains the class.

The index function is called when loading the model.

The models come with its database connection named _db_, the credentials/variables it uses are taken from the `config.php` file. 

Making a query in the model looks like this:

```php
$this->db->run('SELECT * FROM table');
```

You can prepare a query passing an array (or single variable) as the second parameter:

```php
$this->db->run('SELECT * FROM users WHERE id = ?', $id); 
```

_The methods shown above will return the query result as an associative array._

Get the result as a JSON instead of an array:

```php
$this->db->runJson('SELECT * FROM table'); 
```

Export the result to a csv file:

```php
$this->db->toCsv('filename', 'SELECT * FROM users'); 
```


## View

The views should be in the app/views folder with its name in lowercase and with html or php extension.

## Controller

The controllers should be in the main/controllers folder with its name in lowercase and with php extension.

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

## Language

A language must be in the app/languages/{languageOfChoice} folder and have a php extension, the language must have an associative array to return to the class calling it.

A home.php language should look like this:

```php
$data['title'] = 'Wolff';
$data['message'] = 'Hello world';
$data['album'] = 'Sleep Well Beast';
```

## Library

The libraries should be in the app/libraries folder with its name in lowercase and with php extension.

A home.php library should look like this:

```php
namespace Library;

class Home extends \Core\Library {

}
```

A library class must extend from \Core\Library, have its namespace as its route and the class name must be the same as the filename that contains the class.