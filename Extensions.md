The extension system of Wolff is simple and useful for some especial or specific tasks.
What it does is loading every php file inside the extension folder (only if the page doesn't ends in a 404).

An extension file must have the following format:

```php
namespace Extension;

class {filename} {

    public $desc = array(
        'name' => 'The extension name',
        'description' => 'The extension description',
        'version' => 'The extension version',
        'author' => 'The extension author'
    );    


    public function index() {
        //Code
    }

}
```

Keep in mind that the index method is called when the extension is loaded.

The extension filename must match the class name inside it and the file must be inside the extension folder (it's created automatically if it doesn't exists).

The extension class has access to the library, session, cache and upload classes through `$this`.

## Example

A simple extension named SayHello that says Hello two times in every page. 

The name of this file is `sayHello.php` and is inside the extension folder

```php
namespace Extension;

class sayHello {

    public $desc = array(
        'name' => 'Hello',
        'description' => 'Say hello two times to everyone',
        'version' => '1.0.0',
        'author' => 'Usbac'
    );    


    public function index() {
        for ($i = 0; $i < 2; $i++) {
            echo "</br> Hello";
        }
    }

}
```

## Utilities

The extension class has some useful methods.

Get the extension folder path:

```php
$this->extension->getFolder();
```

Create the extension folder if doesn't exists (it is done automatically anyway):

```php
$this->extension->makeFolder();
```

### Extension details

Get all the extensions details:

```php
$this->extension->get();
```

It will return an array with the name, description, version and author of every extension.
If you create the `sayHello.php` extension that was shown above, it will return the following result:

```php
Array
(
    [0] => Array
        (
            [filename] => sayHello
            [name] => Hello
            [description] => Say hello two times to everyone
            [version] => 1.0.0
            [author] => Usbac
        )

)
```

You can also pass a extension name as parameter and it will return only the information of the specified extension:

```php
$this->extension->get('sayHello');
```
