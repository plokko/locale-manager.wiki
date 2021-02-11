# Laravel locale-manager
Generates and manage Javascript Laravel localization and current locale

## Intro
This project is divided in two main indipendent component:

 - the ***locale-manager*** plugin that allows Laravel localization functions to be called from Javascript.
 - The ***PersistentLocale*** middleware that keep track of the user language preferences (via cookies, browser preferences, etc.).


## Package installation
Install with composer 

`composer require plokko/locale-manager`

Laravel >=5.5 should auto discover and register the required services.

If you have laravel <5.5 you need to manually register the provider in your /config/app.php
```php
<?php
//...
   'providers' => [
                 //...
                 //-- Add locale manager --//
                 Plokko\LocaleManager\LocaleManagerServiceProvider::class,
                 //...
   ],
//...
```
To edit configuration parameter publish it with
`php artisan vendor:publish --provider="Plokko\LocaleManager\LocaleManagerServiceProvider" --tag="config"`
then edit your *config\locale-manager.php* configuration file.


After the installation follow [Locale-manager](https://github.com/plokko/locale-manager/wiki/Locale-manager) or [https://github.com/plokko/locale-manager/wiki/PersistentLocale](https://github.com/plokko/locale-manager/wiki/PersistentLocale) pages for their setup.
