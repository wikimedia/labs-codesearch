# This is NOT FOR PRODUCTION
#
# It is instead for the WMCS deployment and local dev.
#
# Source: https://gitlab.wikimedia.org/repos/releng/dev-images/-/tree/main/dockerfiles
# Includes:
# * /usr/bin/composer (inherited from "bookworm")
#
FROM docker-registry.wikimedia.org/dev/bookworm-php-sury

# Install Apache
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y apache2 libapache2-mod-php8.3 \
    && rm /var/www/html/index.html \
    && a2enmod rewrite

# Install PHP and native PHP extensions
#
# * php-apcu for codesearch-frontend
# * php-cli required by Composer
# * php-curl for codesearch-frontend
# * php-mustache for codesearch-frontend, https://pecl.php.net/package/mustache
# * php-zip required by Composer
RUN apt-get update \
    && DEBIAN_FRONTEND=noninteractive apt-get install -y php8.3 php8.3-apcu php8.3-cli php8.3-curl php8.3-mustache php8.3-zip

COPY apache.conf /etc/apache2/codesearch-frontend.conf

COPY . /srv/app/

RUN find /srv/app/static -type f -print0 | xargs -0 sha1sum | sort | sha1sum | head -c 7 > /srv/app/staticversion.txt

# Composer: Build a PSR-4 autoloader
# Don't run `composer install` or `composer update` because we don't
# have any third-party dependencies. This is only for the autoloader.
#
# (If you develop with plain PHP instead of this Dockerfile, then you use
# a Composer package for Mustache as fallback for native php-mustache.)
RUN cd /srv/app/ \
    && rm -rf /srv/app/vendor \
    && /usr/bin/composer dump-autoload -a

WORKDIR /srv/app

EXPOSE 80

USER root

ENTRYPOINT ["/usr/sbin/apache2", "-f", "/etc/apache2/codesearch-frontend.conf", "-D", "FOREGROUND"]
