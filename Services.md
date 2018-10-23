_**Microservice Lumen**_ mette a disposizione dei servizi base utilizzabili attraverso Facades o se nel ApiController che estendono il controller base. Ogni servizio è l'istanza di un service container che è stato appositamente registrato in Core o Auth providers.

### ApiService
Questo servizio è decorato con il trait Fractal che gestisce la serializzazione e l'utilizzo dei Transformer, qui dovrebbero essere inserite tutte quelle funzioni consone alla gestione dei Controller che aiutano il programmatore.

### ResponseService
Il servizio che mette a disposizione tutte quelle funzioni per la gestione delle risposte json. Ogni metodo `success`, `error`, `errorException`, `response` ritorna una risposta json omogenea che permette un facile accesso alle informazioni. Questo servizio deve essere decorato con metodi che agevolano la creazione di una risposta.

### ACLService
Servizio per la gestione dei permessi e dei ruoli del pacchetto `spatie/laravel-permission`, implementa funzioni che agevolano l'utilizzo del pacchetto e mette a disposizione le sue funzioni native

### LogService


### AuthService
[JWT auth](https://jwt.io/introduction/) 