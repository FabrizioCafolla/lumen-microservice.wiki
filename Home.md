### Start code

`cd /microservice-lumen`

`docker run --rm -v $(pwd):/app composer install` (if you use composer docker container)

`docker-compose build`

`docker-compose up -d`

`cp .env.example .env` (for lumen configuration)

`docker-compose exec app php artisan migrate`

`docker-compose exec app php artisan db:seed`

`docker-compose exec app php artisan jwt:secret`

Microservice Lumen [API Documentation](https://fabriziocafolla.com/microservice-lumen/docs/)
 
### Index
1. [Logic behind "Microservice Lumen"](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Logic-behind-%22microservice-lumen%22)
2. [Configuration](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Configuration)
3. [Services](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Services)
4. [Authentication](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Authentication)
5. [Roles & Permissions](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Roles-and-Permissions)
6. [Docker & install](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Docker)
7. [Cache: File & Redis](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Cache:-File-&-Redis)