### Let's go
**Develop env**
    
    cp .env.docker .env
    docker-compose build
    docker-compose up -d
    /*only first time*/
    chmod +x ./setup.sh
    ./setup.sh
    
**prod env**

    docker build --tag microservice-lumen .
    docker run -d -p 9000:9000 --name name-of-container -it microservice-lumen /bin/bash

    /*or pull container from dockergub (tagname: develop or latest)*/
    docker pull fabriziocaf/microservice-lumen:tagname

Microservice Lumen [API Documentation](https://fabriziocafolla.com/microservice-lumen/docs/)
 
### Index
1. [Logic behind "Microservice Lumen"](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Logic-behind-%22microservice-lumen%22)
2. [Configuration](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Configuration)
3. [Services](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Services)
4. [Authentication](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Authentication)
5. [Roles & Permissions](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Roles-and-Permissions)
6. [Docker & install](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Docker)
7. [Cache: File & Redis](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Cache:-File-&-Redis)