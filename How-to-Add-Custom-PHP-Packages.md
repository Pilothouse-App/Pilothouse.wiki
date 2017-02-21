To add additional PHP packages, we'll use a Docker-compose file override to specify a custom Dockerfile which will build our custom PHP container.

If you don't already have one, create a new file in the Pilothouse directory named `docker-compose.custom.yml`.

Anything you add to this file will extend the core docker-compose.yml file. You can use any of the [docker-compose configuration directives](https://docs.docker.com/compose/compose-file/), but we only need the following to create a custom build of the `php` container:

```
version: '2'

services:

  php:
    build:
      context: ./build/php/
```

This tells Docker-compose that we're using version 2 of the syntax (which needs to match the version used in the core `docker-compose.yml`), and that we're extending the `php` service with a custom configuration directory located at `./build/php`.

Create the `./build/php/` directory in the Pilothouse directory, with a file named `Dockerfile` inside it.

This is your custom Dockerfile for the `php` container. You can use any of the [Dockerfile directives](https://docs.docker.com/engine/reference/builder/) in here. In this case you'll probably want your custom php container to build on top of the default `php` container, so you're only adding to the existing configuration, not rebuilding your own from scratch, although you can do that too if you want. Add the following to the Dockerfile:

```
FROM pilothouseapp/php:7.0
```

That tells Docker to use the Pilothouse PHP 7.0 image as a base for whatever comes next. Now, you can add whatever Docker build commands you wish to configure your custom PHP container as desired.

For instance, to install the `pgsql` module for PHP, your custom `php` Dockerfile should look like this:

```
FROM pilothouseapp/php:7.0

RUN apk add --no-cache --virtual .build-deps \
	postgresql-dev

RUN docker-php-ext-install pgsql

RUN apk del .build-deps
```

Finally, to build and start using the new `php` container, run:
```
pilothouse compose build && pilothouse restart
```

Note that the dependencies required for any particular module will be different between packages. Also be sure to create a custom php-xdebug container as well with the same configuration, if you want the module to be available in the php xdebug container.