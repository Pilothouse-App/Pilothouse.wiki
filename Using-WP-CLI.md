WP-CLI commands can be run directly from the host's command line. First, [add the DockerBox `bin` directory to your OS's include path](https://github.com/DockerBox/dockerbox/wiki/Shell-Include-Path-Configuration).

Change to a location in the site directory you wish to run the command against, and run the `wp` command as normal.
```
wp command-to-run --flags
```

To run a WP-CLI command with Xdebug enabled, add the `--xdebug` flag to your command:
```
wp command-to-run --flags --xdebug
```