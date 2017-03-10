Pilothouse supports all versions of PHP currently supported by the PHP maintainers. At the time of this writing, that means that the available PHP versions in Pilothouse are:
* 5.6
* 7.0
* 7.1

The default PHP version is 7.0, which will be used if no flags are present.

To change the PHP version used by a site, you can either add a query arg named `php` containing the version of PHP to use, or set a cookie named `php` containing the desired php version.

```
http://wp.dev/?php=5.6
```

The following bookmarklets can be added to your favorites bar to quickly change PHP versions via a cookie:

Use PHP 5.6

```
javascript:(function(){document.cookie='php=5.6;path=/;';})()
```

Use PHP 7.0
```
javascript:(function(){document.cookie='php=7.0;path=/;';})()
```

Use PHP 7.1
```
javascript:(function(){document.cookie='php=7.1;path=/;';})()
```