### Microservice Lumen, cos'è?
E' un micro servizio per la gestione delle REST API. Uno starter pack per sviluppare la tua applicazione backend partendo da una base solida. Il suo utilizzo principale è ovviamente orientato alla creazione di API per la gestione di un qualsiasi servizio di forntend, inoltre, è predisposto per la gestione di applicazioni microservice oriented questo vuol dire che con gli strumenti che sono messi a tua disposizione è facile implementare microservizi e creare i relativi docker container da caricare su DockerHub, Amazon ECR, Google e Azure Container Registry, per poi essere pronti all'uso con servizi come Amazon ECS, Google Kubernetes Engine etc..  

### Perchè utilizzarlo?
Semplice, grazie ai servizi implementati tra cui: 

Docker e docker-compose per la gestione dei container in ambiente di produzione o di sviluppo; 

Servizi per gestire al meglio Response, ACL, Log e Cache;

Servizio di autenticazione JWT con annessi metodi di gestione dell'utente; 

Configurazione del kernel e del caricamento dell'applicazione.

Comandi Artisan disponibili per creare Controller, Repository, Providers, Transformer file 

![](https://github.com/FabrizioCafolla/microservice-lumen/blob/master/.github/Microservice%20Lumen.png)
***

### Logica
Come illustrato dall'immagine sovrastante il framework basato su Lumen implementa vari servizi e una logica molto semplice ma funzionale per la corretta programmazione di REST API. Quando all'applicazione viene effettuata request il comportamento base:
1. Controllare e gestire la rotta api richiesta dal client, e questo attraverso il versionamento delle API e della mappatuara di esse rende tutto più veloce e intuitivo, inoltre è possibile restringere l'utilizzo delle rotte attraverso i controlli di auth o di permessi.
2. La funzione del controller richiamato dalla rotta viene eseguito, e per la gestione della richiesta avrà tutti i servizi sopra elencati a propria disposizione.
3. Business logic consigliamo la gestione attraverso Repository Pattern che permette l'astrazione della logica dei modelli dati agevolando la manutenzione e la robustezza del codice, si ha a disposizione il comando per creare il repository di un modello che estende già le funzioni base.
4. Quando viene fornita la risposta si ha la possibilità di Trasformarla ciò vuol dire che attraverso il servizio implementato ad-hoc è possibile creare su misura la risposta aggiungendo dati correlati se si ha necessità.
