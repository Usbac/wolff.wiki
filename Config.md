Wolff uses the constants defined in the `system/config.php` file.

You can access to these constants calling some functions from the [standard library](https://github.com/Usbac/Wolff/wiki/Library) too.

The `config.php` file has the following definitions:

* **WOLFF_DEVELOPMENT**: the development status, true if the project is in an development environment, false otherwise (in a development environment all the errors will be displayed).

### Server

* **WOLFF_DBMS**: the database management system, you can choose between 'mysql', 'pgsql' and 'sqlite'.

* **WOLFF_SERVER**: the database host name (usually it’s refered to as localhost).

* **WOLFF_DB**: the database name (you can leave it empty if your page doesn’t require a database connection).

* **WOLFF_USERNAME**: the database username.

* **WOLFF_DBPASSWORD**: the database username password.

### Directories

* **WOLFF_ROOT_DIR**: the directory of the Wolff project.

* **WOLFF_SYS_DIR**: the directory of the system folder.

* **WOLFF_APP_DIR**: the directory of the app folder.

* **WOLFF_PUBLIC_DIR**: the directory of the public folder.

* **WOLFF_EXTENSION_DIR**: the directory of the extension folder.

* **WOLFF_CACHE_DIR**: the directory of the cache folder.

_Keep in mind that these paths are relative to the server root._

_It's recommended not to modify these constants._

### General

* **WOLFF_VERSION**: the current version of Wolff.

* **WOLFF_START**: the start time of the page load, used for the benchmark function.

* **WOLFF_PAGE_TITLE**: the page meta title.

* **WOLFF_MAIN_PAGE**: the site's home page.

* **WOLFF_LANGUAGE**: the site's main language, you can create a new language later and change it if you want.

### Others

* **WOLFF_CACHE_ON**: the cache status, true for enable the use of cache, false for disable it.

* **WOLFF_EXTENSIONS_ON**: the extension status, true for enable them, false for disable them.

* **WOLFF_MAINTENANCE_ON**: the maintenance mode status, true for enable the maintenance, false for disable it.
