You can run queries using the DB connection or the query builder [Easql](https://github.com/Usbac/Wolff/wiki/Query-builder).

First you need to use the `Core\DB` class, then you can use the following methods.

## Methods

### Run

This will run a normal query and return its result.

```php
DB::run('SELECT * FROM table');
```

### Prepared queries

You can prepare a query passing an array (or single variable) as the second parameter:

```php
DB::run('SELECT * FROM users WHERE id = ?', $id); 
```

_The methods shown above will return the query result as an associative array._

### Run JSON

Get the result as a JSON instead of an array:

```php
DB::runJson('SELECT * FROM table'); 
```

### Run CSV

Export the result to a csv file:

```php
DB::runCsv('filename', 'SELECT * FROM users'); 
```

_The first parameter is the desired file name (without extension), the second parameter is the query._

### Last inserted ID

You can get the last inserted ID in the database with `getLastId`:

```php
DB::getLastId();
```

### Last Query

You can get the last query executed with `getLastSql`:

```php
DB::getLastSql();
```

And you can get its arguments with `getLastArgs`:

```php
DB::getLastArgs();
```

Finally you can re run the last query:

```php
DB::runLastSql();
```