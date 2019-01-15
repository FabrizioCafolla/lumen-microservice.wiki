### Let's go
**Develop env**

    /*only first time*/
    chmod +x ./develop.sh 
    ./develop.sh -s
    
    /*utility*/
    ./develop.sh -b 
    ./develop.sh -u
    ./develop.sh -r
    ./develop.sh -d
    ./develop.sh -c "exec name bash (name = one of workspace, redis, mysql or nginx"
    ./develop.sh -c "exec workspace composer update"
    ./develop.sh -c "run redis-cli"
    
     ./develop.sh --help
    -s
      Setup application use it only first time, create volumes and make workdir setup
    -b
      Build all container of docker-compose file
    -u
      Up all container of docker-compose file with -d mode
    -r
      Build and up all container
    -d
      Down all container started
    -c
      Allows to use all the docker-compose commands. (The commands that you want to launch must be contained between " ")
      Example:
       ./develop.sh -c "up -d"
       ./develop.sh -c "build --no-cache"
       
    /*If use normal commands*/
    cd docker-compose
    docker-compose ...
       
**Production env**
    
    docker build --tag microservice-lumen .
    docker run -d -p 9000:9000 --name name-of-container -it microservice-lumen /bin/bash
    docker exec -it name-of-container bash

    /*or pull image from dockerhub (tagname: develop or latest)*/
    docker pull fabriziocaf/microservice-lumen:tagname
    
[Wiki](https://github.com/FabrizioCafolla/microservice-lumen/wiki)

[Documentation Api](https://fabriziocafolla.com/docs/microservice-lumen/)
 
### Index
1. [Logic behind "Microservice Lumen"](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Logic-behind-%22microservice-lumen%22)
2. [Configuration](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Configuration)
3. [Services](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Services)
4. [Authentication](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Authentication)
5. [Roles & Permissions](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Roles-and-Permissions)
6. [Docker & install](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Docker)
7. [Cache: File & Redis](https://github.com/FabrizioCafolla/microservice-lumen/wiki/Cache:-File-&-Redis)