The views use by default a cache system.

When loading a view, a file titled tmp_{fileDirectory}.php will be created in the cache folder if it doesn't exists already, so the view will be loader from that file and any change made to the original file will not be displayed until the cache file expires or is deleted manually.

You can perfectly refresh the cache deleting the cache folder content.

If you want to force a view to don't use the cache system, you can pass a false value to the loader view method as the third parameter.

```php
$this->load->view('home', $data, false);
```

This will force that view to don't use the cache system, keep in mind that the loading time could increase due to this.

## Methods

### Remember

You can specify a life time (in minutes) to a view cache.

After that life time ends, the cache will be deleted automatically.

Example:

```php
$this->cache->remember('home', 60);
```

That will set the life time of the home cache to 60 minutes.

Keep in mind that if a view doesn't have a life time specified, it will use the default life time of the cache class, which is 24 hours.

### Create folder

You can manually create the cache folder if it doesn't exists, using the `createFolder` method.

```php
$this->cache->createFolder();
```

### Exists

If you want to know if a cache file already exists for a view you can use the `exists` method.

```php
$this->cache->exists('home');
```

That will return true if the home cache file exists, false otherwise.

### Clear

You can delete a cache file using the `clear` method.

```php
$this->cache->clear('home');
```

That will delete the home cache file.

If no parameter is pass to the clear method, it will clear all the cache.

### Expired

You can see if a cache has expired using the `expired` method.

```php
$this->cache->expired('home');
```

This will return true if the home cache file has expired.