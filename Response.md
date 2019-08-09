New responses can be made throught the `Response` class. First you need to `use Core\Response` in your class, then you can use the following methods.

## Basics

Creating a new Response:

```php
$response = new Response();
```

The `header`, `remove`, `setStatusCode` and `redirect` methods can be used as chained methods.
Making the process of creating a new Response easier and quicker.

```php
$response->header('Content-Type', 'text/html; charset=utf-8')
         ->setStatusCode(200)
         ->redirect('https://getwolff.com')
         ->go();
```

## Methods

### getHeaders

Returns all the response headers (as an associative array).

```php
$response->getHeaders();
```

### getStatusCode

Returns the response HTTP status code.

```php
$response->getStatusCode();
```

### getRedirect

Returns the response url.

```php
$response->getRedirect();
```

### header

Add a new header to the response.

```php
$response->header('Content-Type', 'text/html; charset=utf-8');
```

The first parameter is the header's key, the second is the header's value.

### remove

Remove a header if it exists.

```php
$response->remove('Content-Type');
```

The parameter must be the desired header's key to delete.

### setStatusCode

Set the HTTP status code.

```php
$response->setStatusCode(200);
```

### redirect

Set the Response's url. 

```php
$response->redirect('https://getwolff.com');
```

The HTTP status code can be pass as an optional second parameter (this will overwrite the previous status code).

```php
$response->redirect('https://getwolff.com', 200);
```

### go

Execute the response with all of its values.

```php
$response->go();
```