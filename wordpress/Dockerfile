FROM php:8.3-fpm-alpine

# Extensions PHP requises par WordPress
RUN apk add --no-cache libpng-dev libjpeg-turbo-dev libzip-dev icu-dev \
 && docker-php-ext-configure gd --with-jpeg \
 && docker-php-ext-install -j"$(nproc)" mysqli gd zip intl opcache exif

# Telechargement de WordPress
WORKDIR /var/www/html
RUN wget -qO- https://wordpress.org/latest.tar.gz | tar xz --strip-components=1 \
 && rm -f wp-config-sample.php

# Configuration
COPY wp-config.php /var/www/html/wp-config.php
COPY php.ini /usr/local/etc/php/conf.d/zz-wordpress.ini
COPY zz-env.conf /usr/local/etc/php-fpm.d/zz-env.conf
RUN chown -R www-data:www-data /var/www/html

EXPOSE 9000
CMD ["php-fpm"]
