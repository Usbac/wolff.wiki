Wolff uses the MVC pattern with extra elements like a Language and Library system.

## Model

The models should be in the main/model folder with its name in lowercase and with php extension.

A home.php model should look like this:


```php
namespace App\Model;

class home extends \System\Model {

    public function index() {

    }
}
```

A model class must extend from \System\Model, have its namespace as its route, have a public index function, and the classname must be the same as the filename that contains the class.

The index function is called when loading the model.

The models come with its database connection named _db_, the credentials/variables it uses are taken from the `config.php` file, so making a query in the model look like this:

```php
$this->db->query('SELECT * FROM table');
```

## View

The views should be in the main/view folder with its name in lowercase and with html or php extension.

## Controller

The controllers should be in the main/controller folder with its name in lowercase and with php extension.

A home.php controller should look like this:

```php
namespace App\Controller;

class home extends \System\Controller {

    public function index() {

    }
}
```

A controller class must extend from \System\Controller, have its namespace as its route, have a public index function, and the classname must be the same as the filename that contains the class.

The index function is called when loading the controller.

## Language

A language must be in the main/language/{languageOfChoice} folder and have a php extension, the language must have an associative array to return to the class calling it.

A home.php language should look like this:

```php
$data['title'] = 'Wolff';
$data['message'] = 'Hello world';
$data['album'] = 'Sleep Well Beast';
```

## Library

The libraries should be in the main/library folder with its name in lowercase and with php extension.

A home.php library should look like this:

```php
namespace App\Library;

class home {

}
```

A library class must have its namespace as its route and the classname must be the same as the filename that contains the class.