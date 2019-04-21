Wolff has its own query builder system which is **Easql**. 

This does not fulfill all the existing query operations but it has the most common ones for avoiding things like code repetition.

To use it you must use `\Utilities\Easql`.

Example of a controller using Easql:

```php
namespace Controller;

use Utilities\Easql;

class Home extends \Core\Controller {

    public function index() {
        Easql::selectAll('table');
    }
}
```

## The basics

The following methods do exists in Easql: **select**, **delete**, **inner**, **left**, **right**, **on**, **where**, **order**, **count**, **distinct**.
The do method it's the one that makes the query and returns the result as an associative array.

Making a SELECT query is quite simple:

```php
Easql::table('tablename')->select()->do();
```

That is the equivalent to this:

```php
SELECT * FROM tablename;
```

You can construct the query part by part instead of using chaining methods.

```php
Easql::table('tablename');
Easql::select();
Easql::do();
```

### Do

The **do** method will execute a query using the variables of easql and then will return its result as an associative array.

### Using arrays

The **where**, **on** and **select** methods can take as parameter a string or an array. When passing an array, it will be imploded into a string using AND or commas as separator (depending of the method obviously).

This both are equal:

```php
Easql::table('tablename')->select('title, description, category');
```

```php
$selection = array('title', 'description', 'category');

Easql::table('tablename')->select($selection);
```

### Method order

In most of the cases the order of the methods doesn't affect the query.

This both are equally valid:

```php
Easql::table('tablename')->select()->where('1')->do();
```

```php
Easql::where('1')->table('tablename')->select()->do();
```

## Selections

A simple SELECT example:

```php
Easql::table('tablename')->select('value1, value2')->do();
```

If no parameter is pass to the **select** method, it will be the equivalent to the SELECT *.

A simple `SELECT * FROM tablename`:

```php
Easql::table('tablename')->select()->do();
```

A `SELECT DISTINCT * FROM tablename` is:

```php
Easql::table('tablename')->select()->distinct()->do();
```

### Count

You can make a count(*) query quite easily, using the **count** method:

```php
Easql::table('tablename')->count()->do();
```

Is the equivalent to:

```php
SELECT COUNT(*) FROM tablename;
```

### Order by

A `SELECT * FROM tablename ORDER BY name`:

```php
Easql::table('tablename')->select()->order('name')->do();
```


## Conditionals

You can do a query with a WHERE statement this way:

```php
Easql::table('tablename')->select()->where('date = NOW()')->do();
```

That is the same as this:

```php
SELECT * FROM tablename WHERE date = NOW();
```

## Joins

You can do Inner Joins, Left Joins and Right Joins using the **inner**, **left** and **right** methods.
The second parameter of a join method is the table abbreviation, it's completely optional since it will be the table name by default.

This:

```php
Easql::table('tablename')->select()->inner('secondtable', 'second')->do();
```

Is the equivalent to this:

```php
SELECT * FROM tablename INNER JOIN secondtable AS second;
```

A join with ON:

This:
```php
Easql::table('tablename')->select()->inner('secondtable', 'second')->on('second.field1 = tablename.field1')->do();
```

Is the equivalent to this:

```php
SELECT * FROM tablename INNER JOIN secondtable AS second ON second.field1 = tablename.field1;
```

## Fast queries

Easql has some methods that doesn't require to call the `do` method. 

Keep in mind that these methods aren't afected by the variables previously declared in Easql, so you don't need to worry about calling the `clear` method before calling these.

### SelectAll

Will make a `SELECT * FROM tablename` query:

```php
Easql::selectAll('tablename');
```

### CountAll

Will make a `SELECT COUNT(*) FROM tablename` query:

```php
Easql::countAll('tablename');
```

### DeleteAll

Will make a `DELETE FROM tablename` query:

```php
Easql::deleteAll('tablename');
```

## Last query

You can get the last query executed by easql calling `getLastQuery`.

```php
Easql::getLastQuery();
```

And you can run the last query calling only the `doLastQuery` method: 

```php
Easql::doLastQuery();
```


## Delete

A `DELETE FROM tablename`:

```php
Easql::delete('tablename')->do();
```

A DELETE with conditions:

```php
Easql::delete('tablename')->where('field = 1')->do();
```

## Clear

After you call the **do** method to run a query, all of the easql variables get cleared automatically.

```php
Easql::order('name');

//At this point the order value of easql is 'name'

Easql::table('tablename')->select()->do();

//At this point the order value of easql is null

```

But sometimes you can call the **clear** method before making a query to make sure everything is clear.

Calling the easql clear:

```php
Easql::clear();
```

So this:

```php
Easql::order('name');

Easql::clear();

Easql::table('tablename')->select()->do();
```

Is the equivalent to this:

```php
SELECT * FROM tablename
```

The order hasn't been executed because of the clear method between it and the do call.