## Request Route Diagram

![image](https://user-images.githubusercontent.com/6912470/165899548-1984ad04-9599-4384-8e7d-2ee43bd79330.png)


## The global.env File Settings
| Variable| Description         |
|:--------------------|:---------------|
| TZ| PHP timezone <br/> Default: `America/New_York`|
| UPLOAD_MAX_FILESIZE |  The maximum size of an uploaded file for PHP <br/> Default: `64M` |
| MAGENTO_RUN_MODE|  Magento Run Mode <br/> Default: `developer`  |
| PHP_MEMORY_LIMIT|   Sets the maximum amount of memory in bytes that a script is allowed to allocate <br/> Default: `4G` <br/> [Magento recommendations](https://devdocs.magento.com/guides/v2.4/install-gde/prereq/php-settings.html#check-php-settings) are: <br/>Compiling code or deploying static assets: 1G <br/> Debugging: 2G <br/> Testing: ~3-4G  |
| PHP_ENABLE_XDEBUG|   Enable XDebug for the Magento 2. <br/> Default: `false`|
| UPDATE_UID_GID|   TBD <br/> Default: `false`|
| DEBUG| Debug docker container <br/> Default: `false`|
| COMPOSER_GITHUB_TOKEN| GitHub Composer Token. <br/> [Create A Token](https://github.com/settings/tokens/new)|
| COMPOSER_MAGENTO_USERNAME|   [Magento 2 Composer MAGEID](https://devdocs.magento.com/guides/v2.4/install-gde/prereq/connect-auth.html)   |
| COMPOSER_MAGENTO_PASSWORD|   [Magento 2 Composer TOKEN](https://devdocs.magento.com/guides/v2.4/install-gde/prereq/connect-auth.html) |
| PHP_IDE_CONFIG| XDebug server name for PHPStorm configuration <br/> Default: `serverName=magento`|
| MAGENTO_ROOT| Magento directory inside a container. <br/> Default: `/var/www/magento`|
 
## Change a Docker Image
When you want to use a different version of php, elasticsearch,redis or other service you may change it at the image node:
```
image: 'sashas777/magento-php:7.4-fpm'
```
There is a [List of Available Images](https://github.com/sashas777/magento-docker-pipelines/wiki/Docker-Images)

Add a request for a new image at the [Github Issue Tracker](https://github.com/sashas777/magento-docker-pipelines/issues).

## PHP Sendmail
All PHP containers have Sendmail connected to the MailHog served by [Local Services](https://github.com/sashas777/magento-docker-pipelines/wiki/Docker-Local-Services).

You may rewrite it at a container level. Create file at `./dev/phpmail.ini` with custom configuration then modify the docker-compose.yml file by adding the following line to the volumes section of the fpm service. The modified volumes section would look like:
```
volumes:
- ./src:/var/www/magento:rw
- ./dev/php-mail.ini:/usr/local/etc/php/conf.d/zz-mail.ini
```

## Multi-Domains Configuration
By the default Nginx configured for one website. [(Configuration)](https://github.com/sashas777/magento-docker/blob/master/nginx/1.9/etc/mapping.conf)
If you wish to modify it you can rewrite it at the dock-compose.yml file by adding the following line to the volumes section of the **web** service. 

/mapping.conf file with the configuration you need and then modify the docker-compose.yml file by adding the following line for web service:
- ./dev/mapping.conf:/etc/nginx/conf.d/a-mapping.conf

```
volumes:
- ./src:/var/www/magento:rw
- ./dev/mapping.conf:/etc/nginx/conf.d/a-mapping.conf

```

## XDebug
##  Fpm/Web/Cli/Nginx/Varnish

