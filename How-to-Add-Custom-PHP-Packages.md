To add additional PHP packages, we'll use a Docker Compose override file to override the PHP container images with our own, which will build on top of the official images.

If you don't already have one, create a new file in the Pilothouse home directory (`~/.pilothouse`) named `docker-compose.custom.yml`.

Anything you add to this file will extend the core docker-compose.yml file. We'll need to tell Docker Compose that we want to use a custom Dockerfile to build images for all of the PHP containers:

```
version: '2'

services:
  php56:
    build:
      context: /Users/{username}/php-images/5.6
  php56-xdebug:
    build:
      context: /Users/{username}/php-images/5.6/xdebug
  php70:
    build:
      context: /Users/{username}/php-images/7.0
  php70-xdebug:
    build:
      context: /Users/{username}/php-images/7.0/xdebug
  php71:
    build:
      context: /Users/{username}/php-images/7.1
  php71-xdebug:
    build:
      context: /Users/{username}/php-images/7.1/xdebug
```

This tells Docker Compose that we're using version 2 of the syntax (which needs to match the version used in the core `docker-compose.yml` file), and that we're extending the `php` containers with a custom configuration directory located in the php-images` directory in our user home directory.

Note that the directory structure in this example follows that of the official PHP images: https://github.com/Pilothouse-App/docker-image-php

Next, inside each of the PHP version directories, create a file named `Dockerfile`, which will be used to build the image. At the top of each Dockerfile, use the `pilothouseapp/php:{version}` as the base image, i.e.

```
FROM pilothouseapp/php:7.0
```

That tells Docker to use the Pilothouse PHP 7.0 image as a base for whatever comes next. Now, you can add whatever [Docker build commands](https://docs.docker.com/engine/reference/builder/) you wish to use to build the custom PHP containers as desired.

For example, to install the `pgsql` module for PHP, your custom `php` Dockerfiles should look like this (replacing the `FROM` PHP versions as appropriate):

```
FROM pilothouseapp/php:7.0

RUN apk add --no-cache --virtual .build-deps \
	postgresql-dev

RUN docker-php-ext-install pgsql

RUN apk del .build-deps
```

Finally, to build and start using the new PHP container, run:
```
pilothouse compose build && pilothouse restart
```

Note that the dependencies required for any particular module will be different between packages, and this example is very basic. The packages you're trying to install may require other dependencies. Remember to create custom {php version}-xdebug container as well with the same configurations, if you want the new modules to be available when using Xdebug.