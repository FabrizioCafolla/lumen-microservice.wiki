# Run code

`cd /microservice-lumen`

`docker run --rm -v $(pwd):/app composer install` (if you use composer docker container)

`docker-compose build`

`docker-compose up -d`

`cp .env.example .env` (for lumen configuration)

`docker-compose exec app php artisan migrate:install`

`docker-compose exec app php artisan db:seed`

`docker-compose exec app php artisan jwt:secret`


[**Install docker guide**](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Docker)