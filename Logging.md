You can know what's happening in your Wolff project using the Logging class.

## Files

The logging files are located by default in the `system/logs` folder. 
Every logging file represents a day and contains logs with the following format:

```
[date] [ip] level: message
```

## Methods

Logging a simple information:

```php
Log::info('Welcome to Wolff.');
```

Obviously there are different levels for the messages, 

| Levels      |
| ------------|
| Emergency           |
| Alert    |
| Critical       |
| Critical       |
| Critical       |
