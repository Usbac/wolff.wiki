Wolff uses the constants defined in the `system/config.php` file.

You can access to these constants calling some functions from the [standard library](https://github.com/Usbac/Wolff/wiki/Library) too.

The config file has the following definitions/keys inside an array named `CONFIG`:

### Server

* **dbms**: the database management system, you can choose between 'mysql', 'pgsql' and 'sqlite'.

* **server**: the database host name (usually it’s refered to as localhost).

* **db**: the database name (you can leave it empty if your page doesn’t require a database connection).

* **db_username**: the database username.

* **db_password**: the database username password.

### Directories

* **root_dir**: the directory of the Wolff project.

* **system_dir**: the directory of the system folder.

* **app_dir**: the directory of the app folder.

* **extension_dir**: the directory of the extension folder.

* **cache_dir**: the directory of the cache folder.

* **public_dir**: the directory of the public folder.

_Keep in mind that these paths are relative to the server root._

_It's recommended not to modify these constants._

### General

* **version**: the current version of Wolff.

* **start**: the start time of the page load, used for the benchmark function.

* **title**: the page meta title.

* **main_page**: the site's home page.

* **language**: the site's main language, you can create a new language later and change it if you want.

### Others

* **development_on**: the development status, true if the project is in an development environment, false otherwise (in a development environment all the errors will be displayed).

* **extensions_on**: the extension status, true for enable them, false for disable them.

* **template_on**: the template system status, true for enable the template in the views, false for disable it.

* **cache_on**: the cache status, true for enable the use of cache, false for disable it.

* **maintenance_on**: the maintenance mode status, true for enable the maintenance, false for disable it.
