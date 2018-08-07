I servizi base di _**Microservice Lumen**_ sono registrati ne `AppServiceProvider` che di default è registrato nel file bootstrap.php

### ApiService
E' il servizio che viene utilizzato dai ApiController per la gestione di funzioni correlate con le api, implementa di default la funzione `transform` che permette di manipolare i dati attraverso i trasformatori.
In questo servizio di base potete inserire tutte le funzioni inerenti alle api che possono servire alla vostra app.

### ResponseService
Il servizio di response implementa funzioni di risposta standard JSON, con tre metodi di default `success` `error` `custom` che ti permettono di rispondere in maniera omogenea in ogni parte del sistema.
Potete aggiungere altri metodi di risposta personalizzati per ogni esigenza.

### HelpersService
Servizio che fornisce gli helpers di Dingo per default, ma ovviamente, possono essere aggiunti tutti quei metodi e proprietà che sono utili al fine dell'app che state implementando.
 
### AuthService
Servizio di autenticazione utente, implementa funzioni di login e registrazione utilizzando lo UserRepository e [JWT auth](https://jwt.io/introduction/) per autenticare le chiamate HTTP con un token che contiene le informazioni necessaria.