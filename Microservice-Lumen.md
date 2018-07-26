# Run code
first step install Docker version 18.03.0-ce ([official guide](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce-1)), and install Git.

second step install Docker compose ([official guide](https://docs.docker.com/compose/install/#install-compose))


`cd /microservice-lumen`

`docker run --rm -v $(pwd):/app composer install` (if you use composer docker container)

`docker-compose build`

`docker-compose up -d`

`cp .env.example .env` (for lumen configuration)

`docker-compose exec app php artisan migrate:install`

`docker-compose exec app php artisan db:seed`