# Handling multiple entries

In most projects, you will want to have a single entry point where you configure all the entries of your dependency injection container.

There are two ways to add multiple entries to your Edict container at once :

## Using setMany

`setMany` takes an array (or an `iterable`) of entries :

```php
$container->setMany([
    'entry1' => value('foo'),
    'entry2' => value('bar'),
    'entry3' => alias('someEntry'),
]);
```

## Using a configuration file

You can use a configuration file to add multiple entries to a container.

Example configuration file :

```php
<?php // config.php

use function IngeniozIT\Edict\{
    value,
    alias,
};

return [
    'entry1' => value('foo'),
    'entry2' => value('bar'),
    'entry3' => alias('someEntry'),
];
```
Loading the entries into the container :

```php
$container->setFromFile('config.php');
```
