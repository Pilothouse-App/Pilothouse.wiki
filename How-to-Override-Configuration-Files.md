All of the configuration files can be overridden by a custom version. Simply duplicate the configuration file, and append `.custom` to the filename before the extension. If a custom version exists, it will be used instead.

Here are the locations of the default configuration files, along with the filename to override it:

| Service      | Path in Pilothouse Dir  | Default Configuration Filename | Custom Configuration Filename |
|--------------|-------------------------|--------------------------------|-------------------------------|
| MySQL        | /config/mysql/          | mysql.conf                     | mysql.custom.conf             |
| Nginx        | /config/nginx/          | nginx.conf                     | nginx.custom.conf             |
| Nginx shared | /config/nginx/partials/ | shared.conf.inc                | shared.custom.conf.inc        |
| PHP          | /config/php-fpm/        | php.ini                        | php.custom.ini                |
| PHP-FPM      | /config/php-fpm/        | php-fpm.conf                   | php-fpm.custom.conf           |
| Xdebug       | /config/php-fpm/        | xdebug.ini                     | xdebug.custom.ini             |
| SSMTP        | /config/ssmtp/          | ssmtp.conf                     | ssmtp.custom.conf             |
| WP-CLI       | /config/wp-cli/         | wp-cli.yml                     | wp-cli.custom.yml             |

Remember to restart Pilothouse after making any configuration file changes.