## Intro
The **locale-manager** plugin allows the 

## Setup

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
