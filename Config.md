Wolff uses the constants defined in the `config.php` file.

You can access to these constants calling some functions from the [standard library](https://github.com/Usbac/Wolff/wiki/Library) too.

The `config.php` file has the following options:

### Server

* **WOLFF_DBMS**: the database management system, you can choose between 'mysql', 'pgsql' and 'sqlite'.

* **WOLFF_SERVER**: the database host name (usually it’s refered to as localhost).

* **WOLFF_DB**: the database name (you can leave it empty if your page doesn’t require a database connection).

* **WOLFF_USERNAME**: the database username.

* **WOLFF_DBPASSWORD**: the database username password.

### Page

* **WOLFF_SYS_DIR**: the directory of the Wolff project relative to the server root, if you have Wolff at your root folder (like: `html_public/`) leave it as '/', if you have Wolff inside a folder named project2, write '/project2/'.

* **WOLFF_APP_DIR**: the directory of the app folder relative to the server root, it's recommended to leave as it is.

* **WOLFF_PUBLIC_DIR**: the directory of the public folder relative to the server root, it's recommended to leave as it is.

* **WOLFF_PAGE_TITLE**: the page meta title.

* **WOLFF_MAIN_PAGE**: the site's home page.

* **WOLFF_LANGUAGE**: the site's main language, you can create a new language later and change it if you want.

### Others

* **WOLFF_CACHE_ON**: the cache status, true for enable the use of cache, false for disable it.

* **WOLFF_EXTENSIONS_ON**: the extension status, true for enable them, false for disable them.

* **WOLFF_MAINTENANCE_ON**: the maintenance mode status, true for enable the maintenance, false for disable it.
