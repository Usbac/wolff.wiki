Beside the custom libraries you can use and create in Wolff, there’s the system library which has some static functions.

If you want to know if the subfolder/home controller exists you can take advantage of the system library functions, using this:

```php
Library::controllerExists('subfolder/home');
```

There are other useful functions like modelExists, viewExists, languageExists and getModelPath, getViewPath, getControllerPath, getLanguagePath, sanitizeURL, etc.

The system library is located in `system/library.php`
