The PersistentLocale will enalble to track user locale preferences and enable optional automatic user locale preference discovery.

## Setup
To enable the plugin just register the middleware by adding *\Plokko\LocaleManager\PersistentLocale* in your */App/Http/Kernel.php* either in your *midddleware* global stack or *middlewareGroups* group:

```php
//...
    /**
     * The application's route middleware groups.
     *
     * @var array
     */
    protected $middlewareGroups = [//can be iether put in $middleware or in a specific middlware group like in this example
        'web' => [
            //...
            \Plokko\LocaleManager\PersistentLocale::class
        ],
//...


```

## Configuration
