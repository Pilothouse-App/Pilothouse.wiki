WP-CLI commands can be run directly from the command line without needing to SSH into the Docker container.

Change to a location in the site directory you wish to run the command against, and run the `wp` command as normal.
```
wp command-to-run --flags
```

To run a WP-CLI command with Xdebug enabled, add the `--xdebug` flag to your command:
```
wp command-to-run --flags --xdebug
```

To change the PHP version used for the command, add the `--php` flag, specifying the PHP version like so:
```
wp command-to-run --flags --php=5.6
```

The `php` flag can be used along with the `xdebug` flag if needed.