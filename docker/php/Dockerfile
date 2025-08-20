# Gunakan image resmi PHP 8.2 dengan Apache
FROM php:8.2-apache

# Instal dependensi yang dibutuhkan
RUN apt-get update && apt-get install -y \
    libicu-dev \
    libzip-dev \
    unzip \
    git \
    && docker-php-ext-install -j$(nproc) intl pdo pdo_mysql zip

# Tambahkan port 81 ke konfigurasi utama Apache
RUN echo "Listen 81" >> /etc/apache2/ports.conf

# Tambahkan port 82 ke konfigurasi utama Apache
RUN echo "Listen 82" >> /etc/apache2/ports.conf

# Set ServerName global untuk mencegah error AH00558
RUN echo "ServerName localhost" >> /etc/apache2/apache2.conf

# Aktifkan mod_rewrite untuk URL yang cantik (pretty URLs)
RUN a2enmod rewrite

# Salin file konfigurasi Virtual Host kustom kita
# Ini akan menimpa konfigurasi default Apache
COPY ./docker/php/vhost.conf /etc/apache2/sites-available/000-default.conf

# Instal Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Set working directory
WORKDIR /var/www/html