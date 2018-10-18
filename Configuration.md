Iniziamo con il dire che il framework Microservice Lumen è basto sul framework lumen e che aggiunge ad esso tutte quelle funzioni necessari per lo sviluppo di REST API. Vi auguriamo un buon uso, e se non trovate alcune funzioni necessaria faccelo sapere.
 
## Providers
**Manager**: è il provider principale che si occupa di gestire il caricamento degli altri service provider, questo lo fa attraverso il file config/providers.php che all'interno ha tre array(globale,locale,produzione), contenente key => value dove la chiave è semplicemente l'identificativo e la value che conterrà il path del provider da registrare.

**Core**: è il provider che regola il core di _"Microservice Lumen"_ occupandosi della registrazione dei Providers dipendeti, la registrazione dei Services implementati, il caricamento delle configurazioni e degli alias, e dei middleware.

**Auth**: è il provider che permette l'avvio dei servizi di autenticazione registrando il provider di Tymon JWT, il servizio di Auth implementato ad-hoc, le configurazioni, gli alias e il middleware.

**App**: è un provider vuoto che consigliamo di utilizzare per gestire la registrazione di nuovi service container, le nuove config etc..

Come aggiungere un nuovo provider, lanciare il comando `php artisan create:provider` una volta creato copiare la stringa del path e aggiungerla in config/providers.php nell'array che si desidera.

## Packages
I pacchetti installati via composer sono per la gestione dell'app nulla vieta la rimozione(ma sicuramente potrebbe comportare dei malfunzionamenti), i seguenti:

`"dingo/api"` gestione delle rotte, auth, e helpers tools

`"league/flysystem"` gestione filesystem e storage

`"tymon/jwt-auth"` gestione auth with JWT

`"spatie/laravel-permission"` gestione permessi e ruoli

`"monolog/monolog"` gestione dei Log di sistema

`"aws/aws-sdk-php-laravel"`gestione aws tools

`"fabrizio-cafolla/lumen-cache-service"` gestione della cache File e Redis (richiama a sua volta `"illuminate/redis"` e `"predis/predis"`)

## Routes
Le rotte predefinite sono quelle di Auth, per la gestione viene utilizzato Dingo, segui la [documentazione](https://github.com/dingo/api/wiki/Creating-API-Endpoints) per la creazione delle rotte