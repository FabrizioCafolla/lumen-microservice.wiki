Welcome to the microservice-lumen wiki!

# Run code

`cd /microservice-lumen`

`docker run --rm -v $(pwd):/app composer install` (if you use composer docker container)

`docker-compose build`

`docker-compose up -d`

`cp .env.example .env` (for lumen configuration)

`docker-compose exec app php artisan migrate`

`docker-compose exec app php artisan db:seed`

`docker-compose exec app php artisan jwt:secret`


[**Install docker guide**](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Docker)

2. [Logic behind "Microservice Lumen"](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Logic-behind-%22microservice-lumen%22)
3. [Configuration](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Configuration)
4. [Services](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Services)
5. [Authentication](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Authentication)
6. [Roles & Permissions](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Roles-and-Permissions)
7. [Docker & install](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Docker)
8. [Cache: File & Redis](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Cache:-File-&-Redis)