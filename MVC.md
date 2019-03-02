Wolff uses the MVC pattern with extra elements like a Language and Library system.

## Model

The models should be in the main/model folder with its name in lowercase and with php extension.

A home.php model should look like this:


```php
class Model_home extends Model {

    public function index() {

    }
}
```

A model class must extend from Model, have a public index function, and the class name must have this format: Model_{nameOfTheFile}.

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
class Controller_home extends Model {

    public function index() {

    }
}
```

A controller class must extend from Controller, have a public index function, and the class name must have this format: Controller_{nameOfTheFile}.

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
class Library_home {

}
```

The class name must have this format: Library_{nameOfTheFile}
