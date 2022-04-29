The docker local environment container in the basic configuration 3 files and may have 1 diretory:
- .env - Environment variables configuration
- docker-compose.yml - Docker compose stack
- global.env - Docker environment variables configuration
- dev - The directory used to keep data for containers and advanced settings (Optional)

## Before You Get Started
1. Install, run and verify that [Docker Local Services](https://github.com/sashas777/magento-docker-pipelines/wiki/Docker-Local-Services) working properly.

## Get Started In 10 Steps
For the predefined configurations you need to: 
1. Create a project directory.
2. Copy a YML file with a pre-configured values to the project directory. [(List Of Pre-configured YML Files)](https://github.com/sashas777/magento-docker-pipelines/wiki/Docker-Local-Environment#pre-configured-local-environment-yml-files)
3. Copy .env  and global.env file to the project directory.
- [The Latest Version Of The .env File](https://github.com/sashas777/magento-docker-pipelines/blob/master/local/Local_Environment/.env)
- [The Latest Version Of The global.env File](https://github.com/sashas777/magento-docker-pipelines/blob/master/local/Local_Environment/global.env)
4. Create an empty directory with name: dev  (Optional)
5. Rename the YML file to docker-compose.yml
6. Edit .env file [(View Instructions)](https://github.com/sashas777/magento-docker-pipelines/wiki/Docker-Local-Environment#edit-the-env-file)
7. Edit global.env file (Optional)
8. Edit docker-compose.yml (Optional)
9. Add entry to the OS hosts file. For example: mag22.test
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
| WEBSITE_DOMAIN| Y | A Local domain for a Magento 2 project. <br/> Example: mag22.test |
| PROJECT_NAME| Y | The project name should be unique in order to run several projects at the same time. Usually it is part of the domain above.<br/> Example: mag22  |


### Update Settings
When any new changes has been added to docker-compose.yml, .env or global.env file you will need to restart containers. You can  run the following commands from the project directory:
```
docker-compose stop
docker-compose up -d 
```

### Update Container's Images
When you want to update container's images run the following commands from the project directory:
```
docker-compose stop
docker-compose pull
docker-compose up -d  
```

## Pre-configured Local Environment YML Files
- Magento 2 + Redis + ElasticSearch + RabbitMQ
- Magento 2 + Redis + ElasticSearch + RabbitMQ + Varnish
- Magento 2 + Redis + ElasticSearch + RabbitMQ + PWA
