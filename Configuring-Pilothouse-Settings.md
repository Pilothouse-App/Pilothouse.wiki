If you wish to override any of the Pilothouse default settings, create a file named `config.yml` in the Pilothouse home directory (`~/.pilothouse`). Using the [YAML](https://en.wikipedia.org/wiki/YAML) format, you can change the following parameters:

* `default_php_version`: The default PHP version.  
  Default: `7.0`
* `sites_directory`: The full path to the sites directory (make sure that you use `/Users/{username}` instead of `~` for your home directory).  
  Default: `{your user profile directory}/Sites`
* `wp_default_username`: The default admin account username for new WordPress sites.  
  Default: `admin`
* `wp_default_password`: The default admin account password for new WordPress sites.  
  Default: `password`