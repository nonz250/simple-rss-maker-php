# 公式の composer:2 イメージは同梱の PHP が新しく、composer.lock の phpspec/prophecy 1.12.1（PHP 8.1 未満が必要）を入れられないため使わない
FROM php:8.0-cli-alpine

COPY --from=composer:2.11 /usr/bin/composer /usr/bin/composer

ENV COMPOSER_HOME=/tmp
ENV COMPOSER_ALLOW_SUPERUSER=1

RUN apk add --no-cache git unzip

WORKDIR /tmp

RUN composer --version

ENTRYPOINT ["composer"]
