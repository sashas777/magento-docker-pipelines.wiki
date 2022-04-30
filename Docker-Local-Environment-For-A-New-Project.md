The docker local environment containers in the basic configuration have 3 files and 2 directories:
- .env - Environment variables configuration
- docker-compose.yml - Docker compose stack
- global.env - Docker environment variables configuration
- dev - The directory used to keep stored data for containers and advanced settings
- src - The directory with a Magento 2 source code

Example of the directory structure:

![image](https://user-images.githubusercontent.com/6912470/165895975-2ed8b614-cdea-45b5-8212-3833015b9e3f.png)


## Before You Get Started
1. Install, run and verify that [Docker Local Services](https://github.com/sashas777/magento-docker-pipelines/wiki/Docker-Local-Services) working properly.

## Get Started In 10 Steps
For the predefined configurations you need to: 
1. Create a project directory. Create an empty directory with the name: `dev`. Create an empty directory with the name: `src`.
2. Copy Magento 2 source code to the `src` directory.
3. Copy a YML file with a pre-configured values to the project directory. [(List Of Pre-configured YML Files)](https://github.com/sashas777/magento-docker-pipelines/wiki/Docker-Local-Environment#pre-configured-local-environment-yml-files)
4. Copy `.env`  and `global.env` file to the project directory.
- [The Latest Version Of The .env File](https://github.com/sashas777/magento-docker-pipelines/blob/master/local/Local_Environment/.env)
- [The Latest Version Of The global.env File](https://github.com/sashas777/magento-docker-pipelines/blob/master/local/Local_Environment/global.env) 
5. Rename the YML file to `docker-compose.yml`
6. Edit `.env` file [(View Instructions)](https://github.com/sashas777/magento-docker-pipelines/wiki/Docker-Local-Environment#edit-the-env-file)
7. Edit `global.env` file (Optional) [(Instructions)](https://github.com/sashas777/magento-docker-pipelines/wiki/Docker-Local-Environment-Advanced-Configuration#the-globalenv-file-settings)
8. Edit `docker-compose.yml` (Optional)
9. Add entry to the OS hosts file. For example: `mag22.test`
```
127.0.0.1 mag22.test
```
**NOTE:** The hosts file location may be unique to a OS. The common hosts file path is C:\Windows\System32\drivers\etc for Windows or /etc/hosts for Linux

10. Run containers from the project directory using the command
```
docker-compose up -d 
```
### Edit The .env File
| Variable| Change Required | Description         |
|:--------------------|:-----|:---------------|
| COMPOSE_CONVERT_WINDOWS_PATHS| N   | Enable path conversion from Windows-style to Unix-style in volume definitions. Users of Docker Machine on Windows should always set this. Defaults to 0. Supported values: true or 1 to enable, false or 0 to disable. |
| WEBSITE_DOMAIN| Y | A Local domain for a Magento 2 project. <br/> Example: `mag22.test` |
| PROJECT_NAME| Y | The project name should be unique in order to run several projects at the same time. Usually it is part of the domain above.<br/> Example: `mag22`  |

## Pre-configured Local Environment YML Files
- Magento 2 + Redis + Elasticsearch + RabbitMQ [View](https://github.com/sashas777/magento-docker-pipelines/blob/master/local/Local_Environment/docker-compose.yml)
- Magento 2 + Redis + Elasticsearch + RabbitMQ + Varnish [View](https://github.com/sashas777/magento-docker-pipelines/blob/master/local/Local_Environment/docker-compose.varnish.yml)
- Magento 2 + Redis + Elasticsearch + RabbitMQ + PWA [View](https://github.com/sashas777/magento-docker-pipelines/blob/master/local/Local_Environment/docker-compose.pwa.yml)

## PWA (In Progress)
`docker-compose exec cli composer require magento/pwa`

##  PWA Venia Concept Sample Data
Please follow [Magento Guide](https://developer.adobe.com/commerce/pwa-studio/guides/packages/venia/sample-data/) for the sample data

## Access
**NOTE:** The ${WEBSITE_DOMAIN} variable replaced based on configuration at the .env file. [(Instructions)](https://github.com/sashas777/magento-docker-pipelines/wiki/Docker-Local-Environment#edit-the-env-file)

The following example where .env file has the value `WEBSITE_DOMAIN=mag22.test`
| Service| Host | Description         |
|:--------------------|:-----|:---------------|
| Magento 2 Website| ${WEBSITE_DOMAIN}   | Example: `mag22.test` |
| Elasticsearch| elasticsearch.${WEBSITE_DOMAIN} | Example: `elasticsearch.mag22.test` |
| RabbitMQ| rabbitmq.${WEBSITE_DOMAIN} | Example: `rabbitmq.mag22.test`  |
| Redis | redis.${WEBSITE_DOMAIN} |  Example: `redis.mag22.test`  |
| Varnish| varnish.${WEBSITE_DOMAIN} |  Example: `varnish.mag22.test`|
| PWA| TBD |  TBD   |