# Getting started with Edict

Welcome! This guide will help you use Edict in your own projects.

## Requirements

To run the latest version of Edict, you need to use **PHP 8.1** or higher.

![PHP from Packagist](https://img.shields.io/packagist/php-v/ingenioz-it/edict.svg)

## Installation

Install Edict with [composer](https://getcomposer.org/):

    composer require ingenioz-it/edict

[![Packagist Version](https://img.shields.io/packagist/v/ingenioz-it/edict)](https://packagist.org/packages/ingenioz-it/edict)

## Basic usage (autowiring)

Let's imagine a class that uses dependency injection.

Here, the class `Hello` takes an object `World` in its constructor :
```php
class World
{
    public function getName(): string
    {
        return 'world';
    }
}
```
```php
class Hello
{
    private World $world;

    public function __construct(World $world)
    {
        $this->world = $world;
    }

    public function sayHello(): void
    {
        echo 'hello ' . $this->world->getName() . PHP_EOL;
    }
}
```

### Without Edict

In order to call `sayHello` without a dependency injection container, you would need to write the following code :
```php
$world = new World();
$hello = new Hello($world);
$hello->sayHello(); // "hello world"
```

### With Edict

Setting up Edict is pretty simple :

```php
$container = new \IngeniozIT\Edict\Container();
```

Now, you don't have to take care of `Hello`'s dependencies anymore because Edict will automatically inject them :

```php
$hello = $container->get(Hello::class);
$hello->sayHello(); // "hello world"
```

In most cases, Edict will figure out how to instantiate the object by itself.