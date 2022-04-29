## Before You Get Started
1. Install, run and verify that [Docker Local Services](https://github.com/sashas777/magento-docker-pipelines/wiki/Docker-Local-Services) working properly.
2. Have at least one project: [Docker Local Environment For A New Project](https://github.com/sashas777/magento-docker-pipelines/wiki/Docker-Local-Environment-For-A-New-Project)

##

**NOTE:** The parameter `-u www` may be skipped in the case of file permission issues.

## Execute A Command In PHP Container
```
docker-compose exec -u www {command} cli
```
Example:
```
docker-compose exec -u www cli bin/magento cron:install
```

## Spin up a New Container And Access The Terminal
The example for cli container:
```
docker-compose run -u www cli bash
```