Wolff uses the constants defined in the `config.php` file.

The `config.php` file has the following options:

### Server

* **DBMS**: the database management system, you can choose between 'mysqli', 'postgresql' and 'pdo'.

* **SERVER**: the database host name (usually it’s refered to as localhost).

* **DB**: the database name (you can leave it empty if your page doesn’t require a database connection).

* **USER**: the database username.

* **PASSWORD**: the database username password.

### Page

* **APP**: the directory of the app relative to the server root, if you have Wolff at your root folder (like: `html_public/`) leave it as '/app/', if you have Wolff inside a folder named project2, write '/project2/app/'.

* **PAGE_TITLE**: the page meta title.

* **MAIN_PAGE**: the site's home page.

* **LANGUAGE**: the site's main language, you can create a new language later and change it if you want.
