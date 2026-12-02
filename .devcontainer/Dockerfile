FROM mcr.microsoft.com/devcontainers/php:1-8.3-bookworm

RUN rm -f /etc/apt/sources.list.d/yarn.list \
    && apt-get update \
    && apt-get install -y --no-install-recommends libicu-dev libzip-dev libpng-dev \
    && docker-php-ext-install pdo_mysql bcmath intl zip gd \
    && rm -rf /var/lib/apt/lists/*
