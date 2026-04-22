FROM php:8.4-fpm-bookworm

ENV TIMEZONE Europe/Moscow

COPY --from=composer:2.8.1 /usr/bin/composer /usr/local/bin/composer

RUN apt-get update && apt-get install -y --no-install-recommends --allow-unauthenticated curl ca-certificates gnupg \
    apt-utils \
    aptitude \
    git \
    iputils-ping \
    libzip-dev \
    zip \
    vim \
    unzip \
    libicu-dev \
    libpq-dev \
    libgmp-dev \
    libffi-dev \
    libssl-dev \
    cron \
    libpng-dev \
    libfreetype6-dev \
    librabbitmq-dev \
    gcc \
    g++ \
    make \
    memcached \
    libxslt1-dev \
    tzdata && \
    echo "date.timezone=${TIMEZONE}" >> /usr/local/etc/php/conf.d/docker-php-tz.ini

#RUN pecl install amqp

RUN docker-php-ext-configure intl && docker-php-ext-install intl
RUN docker-php-ext-install \
    bcmath \
    gd \
    gmp \
    ffi \
    opcache \
    pcntl \
    pdo \
    pdo_pgsql \
    sockets \
    xsl \
    zip

COPY --from=mlocati/php-extension-installer /usr/bin/install-php-extensions /usr/bin/

# Xdebug
#RUN install-php-extensions xdebug && \
#    echo "xdebug.mode=debug" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini && \
#    echo "xdebug.start_with_request=no" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini && \
#    echo "xdebug.client_host=host.docker.internal" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini && \
#    echo "xdebug.client_port=9003" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini

# Node.js Webpack Encore
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - && \
    apt-get install -y --no-install-recommends nodejs

RUN apt-get autoremove --purge -y && \
    apt-get autoclean -y && \
    apt-get clean -y && \
    rm /etc/localtime && \
    ln -snf /usr/share/zoneinfo/$TIMEZONE /etc/localtime && echo $TIMEZONE > /etc/timezone

# Symfony installer
COPY --link \
   --from=ghcr.io/symfony-cli/symfony-cli:latest \
   /usr/local/bin/symfony /usr/local/bin/symfony

