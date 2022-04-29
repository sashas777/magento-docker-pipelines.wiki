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