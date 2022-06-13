You can tell Edict which entry to use when instantiating a class by using [PHP attributes](https://www.php.net/manual/fr/language.attributes.overview.php) directly inside the constructor of that class :


```php
use IngeniozIT\Edict\Inject;

class Database
{
    public function __construct(
        #[Inject('mainDbName')] string $dbName,
        #[Inject('mainDbPassword')] string $password,
    ) {
        /* ... */
    }
}
```

```php
$container->setMany([
    'mainDbName' => value('localhost'),
    'mainDbPassword' => value('admin'),
]);

/* ... */

$container->get(Database::class); // Instance of Database with $dbName = 'localhost' and $password = 'admin'
```
