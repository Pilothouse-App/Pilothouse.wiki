Add this right after the memcached line

```
# Install phpredis extension
RUN git clone https://github.com/phpredis/phpredis.git /usr/src/php/ext/redis/ \
	&& docker-php-ext-configure redis \
	&& docker-php-ext-install redis
```