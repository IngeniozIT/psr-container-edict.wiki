## Setting up the DI container

You can declare new entries by using the `set` method :

```php
use Psr\Container\ContainerInterface;

$container = new IngeniozIT\Edict\Container();
$container->set('entryName', function (ContainerInterface $container) {
    return new MyClass();
});

$container->get('entryName'); // instance of MyClass
```

You can omit the `ContainerInterface` parameter and even use arrow functions to make your declarations shorter :

```php
$container->set('entryName', fn() => new MyClass());

$container->get('entryName'); // instance of MyClass
```

The `ContainerInterface` parameter allows you to use other entries inside an entry :

```php
$container->set('entryUsedInsideAnotherEntry', fn() => 42);
$container->set('entryName', function (ContainerInterface $container) {
        $value = $container->get('entryUsedInsideAnotherEntry'); // 42
        return new MyClass($value);
});

$container->get('entryName'); // instance of MyClass with 42 passed in its constructor
```

## Helpers

Edict comes with a few helpers that will reduce the amount of code needed to setup the container :

### Values

Values are just that : simple values.

```php
use function IngeniozIT\Edict\value;

$container->set('database_user', value('admin'));

$container->get('database_user'); // 'admin'
```

This is a shorthand for :

```php
$container->set('database_user', function (ContainerInterface $container) {
    return 'admin';
});

$container->get('database_user'); // 'admin'
```

### Aliases

Aliases will map an entry to another entry.

This example shows how you can use it to define which implementation of an interface you want to use :

```php

class SqlRepository implements RepositoryInterface
{
    /* ... */
}
```
```php
use function IngeniozIT\Edict\alias;

$container->set(RepositoryInterface::class, alias(SqlRepository::class));

$container->get(RepositoryInterface::class); // SqlRepository object
```

### Lazy load

Lazy loading will only execute the code when the entry is called for the first time.

This example shows how you can use it to lazy load a database instance :

```php
use function IngeniozIT\Edict\lazyload;

$container->set('myDatabase', lazyload(fn() => new PDO(/* ... */)));

$container->get('myDatabase'); // Your PDO instance
$container->get('myDatabase'); // The same PDO instance
```

### Dynamic entries

Dynamic entries will execute the code each time the entry is called :

```php
use function IngeniozIT\Edict\dynamic;

$container->set('myDatabase', dynamic(fn() => new PDO(/* ... */)));

$container->get('myDatabase'); // A PDO instance
$container->get('myDatabase'); // Another PDO instance
```
