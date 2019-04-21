# Wolffie

Wolff has its own CLI application named **Wolffie**, which can help you to automate process, get information about the current Wolff project and more.

To use it just move with your favorite terminal to the system folder inside your Wolff project directory (like this `cd /xampp/htdocs/wolff/system`) and then run the following command:

```
php wolffie.php
```

# Commands

Wolffie has the following general commands.

## List

The list function will show you a list of all the elements available in the project like the controllers, models, views and more.

To call it just write `ls` followed by the element.

Example:
```
ls controllers
```

That will show you a list of all the controllers.

The function can be called followed by one of these commands:

* `controllers`: All the controllers
* `models`: Available models
* `views`: Available views (php and html)
* `extensions`: Available extensions
* `libraries`: Available libraries
* `languages`: Available languages
* `routes`: Declared routes
* `blocked`: Blocked routes
* `redirects`: Route redirections
* `public`: Files in the public folder
* `ip`: IPs in the maintenance mode white list
* `config`: Config constants defined in config.php

## Create

You can create multiple elements in a fast way using the `mk` function.

### Controller

Creating a new controller:

```
mk controller homepage
```

That will create a homepage.php file inside the app/controller folder with the following code inside:

```php
<?php 

namespace Controller; 

class homepage extends \System\Controller { 

    public function index() { 
        //Code
    } 

} 
```

If you specify a path like this:

```
mk controller sub/homepage
```

And the sub folder doesn't exist, it will be created automatically.


### Model

Creating a new model:

```
mk model homepage
```

That will create a homepage.php file inside the app/model folder with the following code inside:

```php
<?php 

namespace Model; 

class homepage extends \System\Model { 

    public function index() { 
        //Code
    } 

} 
```

If you specify a path like this:

```
mk model sub/homepage
```

And the sub folder doesn't exist, it will be created automatically.


### View

Creating a new view:

```
mk view homepage
```

That will create a homepage.php file inside the app/view folder with the following code inside:

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset='utf-8'>
    <meta http-equiv='X-UA-Compatible' content='IE=edge'>
    <title>homepage</title>
    <meta name='viewport' content='width=device-width, initial-scale=1'>
    <link rel='stylesheet' type='text/css' media='screen' href='main.css'>
    <script src='main.js'></script>
</head>
<body>
</body>
</html>
```

If you specify a path like this:

```
mk view sub/homepage
```

And the sub folder doesn't exist, it will be created automatically.


### Library

Creating a new library:

```
mk library homepage
```

That will create a homepage.php file inside the app/library folder with the following code inside:

```php
<?php 

namespace Library; 

class homepage { 

    public function index() { 
        //Code
    } 

} 
```

If you specify a path like this:

```
mk library sub/homepage
```

And the sub folder doesn't exist, it will be created automatically.


### Extension

Creating a new extension:

```
mk extension homepage
```

After running the previous command, you will be asked to enter the extension name, description, version and author.

That will create a homepage.php file inside the extension folder with the following code inside:

```php
<?php

namespace Extension;

class {classname} {

    public $desc = array(
        'name'        => '{name}',
        'description' => '{description}',
        'version'     => '{version}',
        'author'      => '{author}'
    );    


    public function index() {
        //Code
    }

}
```

The text inside brackets will be obviously replaced with the data you introduced.

### Page

Creating a new page:

```
mk page homepage
```

That will create a controller, model and view for the homepage automatically.


### Language

Creating a new language:

```
mk language spanish
```

That will create the spanish folder inside the app/language folder.


### Route

Creating a route

```
mk route page homepage
```

The first parameter after route is the desired route, the second is the controller which will be loaded.

That will add the following code to the Routes.php file inside the system folder:

```php
Route::add("page", function() {
    $this->load->controller("homepage");
});
```


### Block

Creating a block for a route

```
mk block homepage
```

That will add the following code to the Routes.php file inside the system folder:

```php
Route::block("homepage");
```

The first parameter after route is the desired route to block.


### Redirect

Creating a redirection for a route

```
mk redirect original homepage
```

That will add the following code to the Routes.php file inside the system folder:

```php
Route::redirect("original", "homepage");
```

The first parameter after route is the origin route, the second is the destiny.

You can pass an optional third parameter which will be the HTTP response code like this:

```
mk redirect original homepage 200
```

### IP

Adding an IP to the maintenance mode white list:

```
mk ip 192.168.0.1
```

## Delete

You can delete elements using the `rm` function followed by the element type and name.

Example, deleting the homepage controller

```
rm controller homepage
```

That will delete the homepage.php file in the app/controller folder.

The same can be applied to a `model`, `library`, `language`, `ip` or `extension`.

When deleting a view, the file extension must be specified, since a view can be a php, html or phtml file.

Example deleting the homepage view

```
rm view homepage.html
```


## Export

This will export the indicated query in a .csv file.

Example:
```php
export SELECT * FROM tablename WHERE 1
```

That will export all the content of the table named tablename in a .csv file and will put it inside the _cli_ folder.


## Set

You can change the constants defined in the config.php file using the set function.

Easy example changing the language to spanish:

```
set language 'spanish'
```

That will replace the line where the language is defined with this:

```php
define('WOLFF_LANGUAGE', 'spanish');
```

Keep in mind that when calling the set function, the constant name doesn't need to be uppercase.

## Help

The help function will give you information about the available functions in Wolffie, it's something like this wiki page.

You can write help followed by one of the general commands explained here to read information about that command.

## Version

Calling the `version` function, will give you the current Wolff version.

Keep in mind that the version is specified in the composer.json file.

## E

Calling the `e` function will close the Wolffie application.