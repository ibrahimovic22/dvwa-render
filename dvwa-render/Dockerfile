FROM php:7.4-apache

RUN apt-get update && apt-get install -y \
    git \
    && rm -rf /var/lib/apt/lists/*

RUN docker-php-ext-install mysqli && docker-php-ext-enable mysqli

RUN git clone https://github.com/digininja/DVWA.git /var/www/html
WORKDIR /var/www/html

COPY config.inc.php /var/www/html/config/

RUN chown -R www-data:www-data /var/www/html
