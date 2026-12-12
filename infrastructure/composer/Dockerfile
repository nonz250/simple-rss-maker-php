# 依存の解決とインストールを php コンテナと同じ PHP のバージョンで行う
FROM php:8.0-cli-alpine

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

ENV COMPOSER_HOME=/tmp

WORKDIR /tmp

RUN composer --version

ENTRYPOINT ["composer"]
