## Intro
The **locale-manager** plugin allows to use the Laravel localization functions directly from Javascript.

## Configuration parameters
The configuration setting in *locale-manager* config file that will affect this plugin are:
- **allowed_locales** - string[] - List of allowed locales, default `['en']`
- **expose_js_trans** - string|string[]- Name of the translation files or message to parse to Javascript, default '*'.
Accepted values:
  - '*' - all translation files will be visible from Javascript
  - ['_translation-file-name_',] - Will expose to Javascript all the translation in said files, ex.: `['validation']`
  - ['_translation-id_',] - Will expose to Javascript only the selected messages, ex.: `['validation.accepted','validation.between.numeric']`
- **single_file** - boolean -  If true all the translation of all locales will be generated in a single file, if set to false will be generated a translation file for each locale to optimize loads (a user rarely switch language so loading all messages for all locales is not optimal); default true
- **target_path** - string - Absolute path where the translation files will be generated, defaults to `public_path('js/trans')`
- **target_url** - string - Public url path to translation files, defaults to '/js/trans'
- **messagefile_prefix** - string - Prefix for translation files (ex. 'trans' prefix for en locale will generate trans.en.js file), defaults to 'trans' 
- **versioning** - boolean - If true will enable cache busting (similar to Laravel Mix versioning) for traslation files, defaults to true
- **versioning_cache** - boolean - If true will enable caching optimization for versioning, defaults to true
- **js_class** - string - Name of the localization variable in the page, defaults to 'Localization'

## Setup
After you have installed the package you need to setup few things on Javascript and blade templates:

### Add locale files to the page
To enable translation cache add the **@translation** blade directive in your head ***after*** you included your Javascript files.
Note that the html tag lang attribute **must** be set correctly (as in example) to make this plugin work correctly.

```php
<!DOCTYPE html>
<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">
<head>
<!--....-->
<!-- Javascript files -->
<script src="{{ url(mix('/js/manifest.js')) }}" ></script>
<script src="{{ url(mix('/js/vendor.js')) }}" ></script>
<script src="{{ url(mix('/js/app.js')) }}" ></script>

<!-- Load locales -->
@locales
<!--....-->
</head>
<!--....-->

```

### Add translation libraries to your Javascript
To add localization support you must add the *Localization* library to your app and make it publicly accessible from the page
```js
//-- Javascript translations --//
import Localization from '../../vendor/plokko/locale-manager/assets/js/Localization';

window.Localization = new Localization();

```
Note that the public variable must be the same set in **locale-manager.js_class** config (ex: if you want to use it in *window.MyCustomTrans* *locale-manager.js_class* must be set to *'MyCustomTrans'*).

Available Javascript methods:
- `getLocale():string` - Return current page locale
- `trans(key:string, replace?:Object = {}, locale?:string|null):any`- Similar to Laravel **trans**, return the translation for the given key
- `trans_choice(key:string,count?:number = 1, replace?:Object = {},locale?:string|null ):any` - Similar to Laravel **trans_choice** plurarization function returns the translation for the given key and number of elements.
For all this function locale parameter is optional and must be used only if the locale was loaded or the translation is loaded as a single file.

Example usage:
```js
let currentLocale = Localization.getLocale();
let test1 = Localization.trans('my.trans.id',{replace:'value'});
let test2 = Localization.trans_choice('my.trans.id',2,{replace:'value'});
```

You can also add this function to all your Vue.js components via a mixin declaration in your app.js:
```js
// Vue trans mixin
Vue.mixin({
    methods:{
        trans: window.Localization.trans ,
        trans_choice: window.Localization.trans_choice ,
    },
    filters:{
        trans:(s) => window.Localization.trans(s),
    }
});

```

### Generating the translation files
Every time you add or edit your translation files or edit locale-manager config the translation cache must be regenerated via the `$php artisan locale-manager:generate` command.
