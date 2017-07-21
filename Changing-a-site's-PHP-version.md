Pilothouse supports all versions of PHP currently supported by the PHP maintainers. At the time of this writing, that means the available PHP versions in Pilothouse are:
* 5.6
* 7.0
* 7.1

The default PHP version is 7.0, which will be used if no flags are present. You can [change the default PHP version](https://github.com/Pilothouse-App/pilothouse/wiki/Configuring-Pilothouse-Settings) if you wish.

To change the PHP version used by a site, you can either set a cookie in the browser named `php` containing the desired php version, or add a query argument named `php` to the URL, like so:

```
http://wp.dev/?php=5.6
```

To set the PHP version cookie, use the bookmarklets below, or run the following code in the console, changing `7.0` to the desired PHP version:
```
document.cookie='php=7.0;path=/;';
```

The following bookmarklets can be added to your favorites bar to quickly change the PHP version cookie:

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