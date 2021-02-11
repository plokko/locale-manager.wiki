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

- **allowed_locales** - string[] - List of allowed locales that the user can choose, default `['en']`
- ***match_user_preferences*** - boolean -  Tries to match user's language preferences from Accept-Language headers, if disabled uses system default ignoring user preferences; defaults to true
- ***locale_cookie_name*** - string -Cookie name where the current user locale preference is stored

## Use
The middleware will automatically detect and set the app locale to the preferred user language, to detect current locale simply use the standard `App::getLocale()` function.
To change the locale programmatically simply use the `App::setLocale($locale)` function; the plugin will automatically set the user language to the defined value before returning the response to the user.

To allow the user to get and set the locale you could for example create a route like this:
```php
Route::get('/locale/{locale?}',function($locale=null) {
        if ($locale) {
            //Set locale
            if (!in_array($locale,config('locale-manager.allowed_locales')))
                abort(400, 'locale not available!');

            App::setLocale($locale);
        }

        return response()->json([
            'locale' => App::getLocale(),
        ]);
    });

```