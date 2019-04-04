The template system of Wolff allows you to write cleaner PHP code in your views, avoiding things like the PHP tags.

It only works in the views and is completely optional, so you can write normal PHP code if you want to.

## Variables

When loading a view from a controller, you can pass as parameter an associative array with data in it:

```php
$data['message'] = 'Hello world';
$this->load->view('page', $data);
```

 then in the view you can print the variables that are in that array using the brackets tag, this way:
```php
{{$message}}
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

To write conditional statements, put your variable before an interrogation symbol, all of this inside brackets. 

```php
{ $foo? }
    // code
{?}
```

That is the equivalent to this:

```php
<?php if ($foo): ?>
    // code
<?php endif; ?>
```

To write else if:

```php
{ $foo? }
    // code
{ else $foo2 }
    // more code
{?}
```

## Loops

You can write for loops the following way:

```php
{ for $array as $key=>$value }
    // code
{ for }
```

That is the equivalent to this:

```php
<?php foreach ($array as $key=>$value): ?>
    // code
<?php endforeach; ?>
```

You can also write for loops this way:

```php
{ for $array as $element }
    // code
{ for }
```

## Functions

The template system of Wolff has some abbreviated functions to make the code cleaner.

To use a function only write its' name followed by a vertical bar and then the variable, all inside the print tags. 
Like this:

```php
{{ upper|$title }}
```

In this case, that will print the `$title` variable in uppercase.

### List

This are the available functions and their PHP equivalent:

| Template  | PHP Function     | Description                                    |
| ----------|----------------- |------------------------------------------------|
| especial  | htmlspecialchars | converts predefined characters to HTML entities|
| upper     | strtoupper       | all text to uppercase                          |
| lower     | strtolower       | all text to lowercase                          |
| upperf    | ucfirst          | first letter to uppercase                      |
| length    | strlen           | string length                                  |
| title     | ucwords          | all first word letters to uppercase            |
| md5       | md5              | md5 hash value                                 |
| countwords| str_word_count   | number of words                                |
| trim      | trim             | whitespace stripped from the beginning and end |
| nl2br     | nl2br            | insert HTML line breaks before newlines        |