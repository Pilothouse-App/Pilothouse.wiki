*Note: This document is now deprecated as Redis is now part of the develop branch.*

In order to add Redis support, we need to modify and create a few files.

First off we need to add a Redis container, we can do so by describing it in our `docker-compose.custom.yml` file in the root of our `pilothouse` directory.

That file would now look like this:

```yml
version: '2'
services:
  redis:
    image: "redis:3-alpine"
    ports: 
      - 6379:6379
```

That will create the Redis container, however, because PHP requires some way to interface with Redis, we will need to add the [PHP Redis extension](https://github.com/phpredis/phpredis).

I will be adding this to the `PHP 7.0` and `PHP 7.0-xdebug` containers, feel free to add to all/any version of PHP you desire.

Again, modifying the `docker-compose.custom.yml` file, it now looks like this:

```yml
version: '2'
services:
  redis:
    image: "redis:3-alpine"
    ports: 
      - 6379:6379

  php70:
    extends:
      service: php56
    build:
      context: ./build/php70/

  php70-xdebug:
    extends:
      service: php56
    build:
      context: ./build/php70-xdebug/
```

Next we need to add those directories and files that our `build` references. Create a `build` directory at the root of the pilothouse repo and then a directory each for `php70` and `php70-xdebug`. 

Inside each of those directories, create a `Dockerfile` file and place inside of the files:


Add this right after the memcached line

PHP 7.0:
```
FROM pilothouseapp/php:7.0-xdebug

# php-redis
ENV PHPREDIS_VERSION 3.1.2

RUN docker-php-source extract \
    && curl -L -o /tmp/redis.tar.gz https://github.com/phpredis/phpredis/archive/$PHPREDIS_VERSION.tar.gz \
    && tar xfz /tmp/redis.tar.gz \
    && rm -r /tmp/redis.tar.gz \
    && mv phpredis-$PHPREDIS_VERSION /usr/src/php/ext/redis \
    && docker-php-ext-install redis \
    && docker-php-source delete
```

PHP 7.0-xdebug:
```
FROM pilothouseapp/php:7.0-xdebug

# php-redis
ENV PHPREDIS_VERSION 3.1.2

RUN docker-php-source extract \
    && curl -L -o /tmp/redis.tar.gz https://github.com/phpredis/phpredis/archive/$PHPREDIS_VERSION.tar.gz \
    && tar xfz /tmp/redis.tar.gz \
    && rm -r /tmp/redis.tar.gz \
    && mv phpredis-$PHPREDIS_VERSION /usr/src/php/ext/redis \
    && docker-php-ext-install redis \
    && docker-php-source delete
```

Note the only difference is in the `FROM` line, the xdebug version is pulling the PHP container that has xdebug.

Once you have created all those files, run the following commands:

```
pilothouse down
pilothouse compose build
pilothouse up
```