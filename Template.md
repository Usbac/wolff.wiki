The template system of Wolff allows you to write cleaner PHP code in your views, avoiding things like the PHP tags.

## Variables

When loading a view from a controller, you can pass as parameter an associative array with data in it:

```php
$data['message'] = 'Hello world';
$this->load->view('page', $data);
```

 then in the view you can print the variables that are in that array using the brackets tag, this way:
```php
{{message}}
```

This will print the 'message' key in the data array, is the equivalent to:

```php
<?php echo $data[´message´]; ?>
```

All the variables in the data array are accessible from the view without needing to refer to the data array. This `$variable` is the equivalent to this `$data['variable']`.

## Tags

In Wolff you can use the replacement of the old php tags, which are `{%` for `<?php` and `%}` for `?>`.

Instead of this:

```php
<?php foreach ($array as $key => $value): ?>
    //code
<?php endfor ?>
```

You can do this:

```php
{% foreach ($array as $key => $value): %}
    // code
{% endfor %}
```

## Conditionals

There's the short way for doing conditional if statements.

Instead of this:

```php
<?php if ($variable): ?>
    // code
<?php endif ?>
```

You can do this:

```php
{% variable %}?
    // code
{% endif %}
```

The template system of Wolff only works in the views and is completely optional, so you can write normal php code if you want to.