Microservice Lumen utilizza Docker per avviare l'intero progetto così permettendo un sistema scalabile e facile da mantenere. I servizi principali richiesti sono quattro: `PHP 7.2.2` `MySQL` `Redis` `Nginx` questi permettono l'avvio dell'applicazione in ambiente locale e in produzione (anche se la maggior parte delle volte in produzione mysql e redis sono su macchine separate). 

L'utilizzo di Docker permette una scalabilità orizzontale e facilità l'avvio di nuove macchine dev e prod eseguendo semplici comandi. I file di configurazione si trovano nella cartella `Docker/` del progetto e contiene i file di configurazione per il `web server nginx`(`vhosts.conf` e `web.dockerfile`) e per il `motore php-fpm `(`app.dockerfile`).

### docker-compose.yml

E' il file che permette di lanciare i container prendendo le configurazione dalla cartella sopraindicata.

### Docker & docker-compose install

first step install Docker version 18.06.1-ce ([official guide](https://docs.docker.com/install/linux/docker-ce/ubuntu/#install-docker-ce-1)), and install Git.

second step install docker-compose version 1.23.1, ([official guide](https://docs.docker.com/compose/install/#install-compose))

**_If you start the MySQL and Redis containers, a folder will be created in the root directory called `image` and it will contain the data of the db in local_**
