Instead of managing the $_SESSION variable directly, you can use the Wolff session class. Every controller and model has one named session.

All the session functions work with the time expressed in minutes unless it’s specified here.

Declaring a session variable:

```php
$this->session->set($name, $value);
```

Getting a session variable:

```php
$this->session->get($name);
```

Check if a session variable exists:

```php
$this->session->has($name);
```

Deleting a session variable:

```php
$this->session->delete($name);
```

Getting variable time (in seconds):

```php
$this->session->getVarTime($name);
```

Getting variable time with format (Hours, minutes and seconds):

```php
$this->session->getVarTime($name, true);
```

Setting variable time:

```php
$this->session->setVarTime($name, $time);
```

Adding variable time:

```php
$this->session->addVarTime($name, $time);
```

Set session global time:

```php
$this->session->setTime($time);
```

Get session global time (in seconds):

```php
$this->session->getTime();
```

Get session global time with format (Hours, minutes and seconds):

```php
$this->session->getTime(true);
```

Get session remaining global time (in seconds):

```php
$this->session->getRemainingTime();
```

Get session remaining global time with format (Hours, minutes and seconds):

```php
$this->session->getRemainingTime(true);
```

Set a flash variable (will be destroyed on next HTTP response):

```php
$this->session->setFlash($name, $value);
```

Get a flash variable:

```php
$this->session->getFlash($name);
```

Unset session:

```php
$this->session->empty();
```

Destroy session:

```php
$this->session->kill();
```