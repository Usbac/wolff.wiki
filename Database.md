You can run queries using the DB connection. First you need to `use Core\DB` in your class, then you can use the following methods.

## Methods

### Run

The `run` method returns a stdClass.

```php
DB::run('SELECT * FROM table');
```

You can prepare a query passing an array or single variable as the second parameter.

```php
DB::run('SELECT * FROM users WHERE id = ?', $id); 
```

Get the query result as an associative array with the `rows` property.

```php
DB::run('SELECT * FROM table')->rows;
```

Get the query result as an associative array sliced.

```php
DB::run('SELECT * FROM table')->limit(0, 5);
//Only the 5 first rows will be returned
```

Get the first element of the query result with the `first` method.

```php
DB::run('SELECT * FROM table')->first();
```

Count the query rows.

```php
DB::run('SELECT * FROM table')->count();
```

### Run JSON

Get the result as a JSON instead of an array.

```php
DB::runJson('SELECT * FROM table'); 
```

### Last inserted ID

Returns the last inserted ID in the database.

```php
DB::getLastId();
```

### Last statement

Returns the last PDO statement executed.

```php
DB::getLastStmt();
```

### Last Query

Returns the last query executed.

```php
DB::getLastSql();
```

And you can get its arguments with `getLastArgs`.

```php
DB::getLastArgs();
```

Finally you can re run the last query:

```php
DB::runLastSql();
```

### Table exists

Returns true if the specified table exists, false otherwise.

```php
DB::tableExists('users');
```

### Column exists

Returns true if the specified column exists, false otherwise.

```php
DB::columnExists('users', 'user_id');
```

The first parameter is the table where the column is, the second is the column name.

### Get schema

Returns the complete database schema 

```php
DB::getSchema();
```

Example result:
```php
Array
(
    //Table category
    [category] => Array
        (
            [0] => Array
                (
                    [Field] => category_id
                    [Type] => int(11)
                    [Null] => NO
                    [Key] => PRI
                    [Default] => 
                    [Extra] => auto_increment
                )

            [1] => Array
                (
                    [Field] => name
                    [Type] => varchar(155)
                    [Null] => NO
                    [Key] => 
                    [Default] => 
                    [Extra] => 
                )
        )

    //Table portfolio
    [portfolio] => Array
        (
            [0] => Array
                (
                    [Field] => portfolio_id
                    [Type] => int(11)
                    [Null] => NO
                    [Key] => PRI
                    [Default] => 
                    [Extra] => auto_increment
                )

            [1] => Array
                (
                    [Field] => title
                    [Type] => varchar(150)
                    [Null] => NO
                    [Key] => 
                    [Default] => 
                    [Extra] => 
                )

            [2] => Array
                (
                    [Field] => description
                    [Type] => varchar(255)
                    [Null] => NO
                    [Key] => 
                    [Default] => 
                    [Extra] => 
                )

            [3] => Array
                (
                    [Field] => category_id
                    [Type] => int(11)
                    [Null] => NO
                    [Key] => MUL
                    [Default] => 
                    [Extra] => 
                )
        )
)
```

### Get table

Returns the schema of the specified table.

```php
DB::getTableSchema('user');
```

## Fast methods

The DB class has some fast methods you can use

### Select All

Will return the result of a `SELECT * FROM` query.
```php
DB::selectAll('users'); 
```
Equivalent to: `SELECT * FROM users`.

You can do the same with conditions:

```php
DB::selectAll('users', 'id = ?', [1]); 
```
Equivalent to: `SELECT * FROM users WHERE id = 1`.

The first parameter is the table name, the second is the where condition, the third is the argument array.

### Count All

Will return the result of a `SELECT COUNT(*) FROM` query.

```php
DB::countAll('users'); 
```

Equivalent to: `SELECT COUNT(*) FROM users`.

You can do the same with conditions:

```php
DB::countAll('users', 'id = ?', [1]); 
```

Equivalent to: `SELECT COUNT(*) FROM users WHERE id = 1`.

The first parameter is the table name, the second is the where condition, the third is the argument array.


### Delete All

Will return the result of a `DELETE FROM` query.
```php
DB::deleteAll('users'); 
```
Equivalent to: `DELETE FROM users`.

You can do the same with conditions:

```php
DB::deleteAll('users', 'id = ?', [1]); 
```

Equivalent to: `DELETE FROM users WHERE id = 1`.

The first parameter is the table name, the second is the where condition, the third is the argument array.
