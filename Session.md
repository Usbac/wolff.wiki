Instead of managing the $_SESSION variable directly, you can use the Wolff session class. Every controller and model has one named session.

All the session methods work with the time expressed in minutes (unless it’s specified here).

## Methods

### General

Start the session:

```php
$this->session->start();
```

Get the quantity of session variables:

```php
$this->session->count();
```

Set session global time:

```php
$this->session->setTime(10);
```

Get session time (in seconds):

```php
$this->session->getTime();
```

Get session time with format (Hours, minutes and seconds):

```php
$this->session->getTime(true);
```

Get session remaining time (in seconds):

```php
$this->session->getRemainingTime();
```

Get session remaining time with format (Hours, minutes and seconds):

```php
$this->session->getRemainingTime(true);
```

Unset session:

```php
$this->session->empty();
```

Destroy session:

```php
$this->session->kill();
```

### Variables

Declaring a session variable:

```php
$this->session->set('name', $value);
```

Getting a session variable:

```php
$this->session->get('name');
```

Check if a session variable exists:

```php
$this->session->has('name');
```

Deleting a session variable:

```php
$this->session->delete('name');
```

Getting variable time (in seconds):

```php
$this->session->getVarTime('name');
```

Getting variable time with format (Hours, minutes and seconds):

```php
$this->session->getVarTime('name', true);
```

Setting variable time:

```php
$this->session->setVarTime('name', 10);
```

Adding time to a variable:

```php
$this->session->addVarTime('name', 10);
```

Set a flash variable (will be destroyed on next HTTP response):

```php
$this->session->setFlash('name', $value);
```

Get a flash variable:

```php
$this->session->getFlash('name');
```