# Welcome to the microservice-lumen wiki!

## Run code
first step install Docker version 18.03.0-ce ([official guide](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce-1))

second step install Docker compose ([official guide](https://docs.docker.com/compose/install/#install-compose))


`cd /microservice-lumen`

`docker-compose build`

`docker-compose up -d`

`docker-compose exec app php artisan migrate:install`