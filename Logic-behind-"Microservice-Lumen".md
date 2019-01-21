### Microservice Lumen, cos'è?
E' un micro servizio per la gestione backend della tua applicazione utilizzando l'architettura REST API. Questo pacchetto è uno scaffold che fornisce una base solida per la creazione della tua app backend. Il suo utilizzo principale è ovviamente orientato alla creazione di API per la gestione di un qualsiasi servizio di forntend, inoltre, è microservice oriented questo vuol dire che con gli strumenti che sono messi a tua disposizione è facile buildare e implementare docker image e docker container sia in ambiente di sviluppo che di produzione permettendo in modo semplice caricare su DockerHub, Amazon ECR, Google e Azure Container Registry, l'immagine che sarà utilizzata da come: Amazon ECS, Google Kubernetes Engine etc..  

### Perchè utilizzarlo?
Semplice, grazie a tutto quello messo a disposizione: 

Docker (prod.) e docker-compose (dev.) per la gestione delle immagini, dei container e dei volumi; 

Integrazione pacchetto [core-microservice](https://github.com/FabrizioCafolla/core-microservice) che garantisce il funzionamento di tutti i servizi implementati; 

Utilizzo di pacchetti per gestione delle [Risposte](https://github.com/FabrizioCafolla/response-http), della [Cache](https://github.com/FabrizioCafolla/cache-system), delle [Risorse](https://github.com/FabrizioCafolla/resources-manager);

Servizi di autenticazione JWT, di ACL, di Log, e di Status; 

Comandi Artisan disponibili per creare Controller, Repository, Providers, Transformer 

Gestione caricamento dei Provadiers, Alias, Middleware attraverso file di configurazione.

![](https://github.com/FabrizioCafolla/microservice-lumen/blob/master/.github/Microservice-lumen-image.jpg)

### Logica
La composizione della cartella di progetto è semplice:

* `\application` file app lumen che conterra tutta la logica applicativa

* `\docker-compose` file per la creazione delle immagini e dei container per ambiente di develop

* `Dockerfile` è il file che permette di creare l'immagine dell'applicazione per l'utilizzo in produzione

* `dockerignore` file che esclude alcuni elementi quando l'immagine prod viene creata

* `develop.sh` comando shell per eseguire in modo semplice alcuni script docker-compose 

L'immagine sovrastante mostra il semplice funzionamento di un'app basata su Laravel\Lumen, però è da notare alcune logiche, come ad esempio vengono recuperati i dati dal DB utilizzando Repository pattern, o come vengono mostrate attraverso i Trasformers etc.. I vari servizi implementati permettono lo sviluppo della tua applicazione con logiche funzionali alle corretta programmazione. Quando il container workspace viene interrogato sulla porta 9000 da un qualsiasi webserver (in ambiente dev è: Nginx) viene avviato l'iter normale di una applicazione Laravel\Lumen:
1. Le rotte disponibili, che consigliamo di versionare, possono essere protette da middleware già implementati o personalizzati
2. Il controller RESTful (anchessi consigliamo di versionare come nello scafold del progetto) chiamato gestisce la richiesta del client, se estende la classe LumenController del pacchetto core-microservice avrà già a disposizione tutti i servizi disponibili, una volta eseguita la logica della funzione richiamata se è necessario mandare una risposta consigliamo l'utilizzo del pacchetto ResponseHttp che implementa funzioni per creare in modo semplice le risposte REST
3. Business logic consigliamo la gestione attraverso Repository Pattern che permette l'astrazione della logica dei modelli dati agevolando la manutenzione e la robustezza del codice, si ha a disposizione il comando per creare il repository di un modello che estende già le funzioni base.
4. Quando viene fornita la risposta si ha la possibilità di Trasformarla ciò vuol dire che attraverso il servizio implementato ad-hoc è possibile creare su misura la risposta aggiungendo dati correlati se si ha necessità.

