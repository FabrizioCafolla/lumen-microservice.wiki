Microservice Lumen implementa vari pacchetti per la gestione di ambiti diversi. Il `.env` è un file molto importante che contiene le configurazioni dei package utilizzati.

**app/bootstrap.php**

E' predisposto per registrare i ServiceProvider che permettono di utilizzare tutte le funzionalità di _Microservice Lumen_

Registrazione servizio dingo + JWT per l'auth delle rotte
`$app->register(App\Providers\AuthServiceProvider::class);`

Provider per il pacchetto JWT
`$app->register(Tymon\JWTAuth\Providers\LumenServiceProvider::class);`

Provider per l'utilizzo del filesystem
`$app->register(Illuminate\Filesystem\FilesystemServiceProvider::class);`

Provider per il pacchetto dingo
`$app->register(Dingo\Api\Provider\LumenServiceProvider::class);`

Registrazione servizi base di microservice lumen
`$app->register(App\Providers\AppServiceProvider::class);`

**Importante**: se dovete aggiungere nuovi servizi inseriteli nel AppServiceProvider, a meno che non sia necessaria una separazione logica.

Inoltre importa le configurazioni necessarie al sistema per funzionare.

**routes/web.php**

La gestione delle `route` è demandata la pacchetto [dingo/api](https://github.com/dingo/api) che permette tramite metodi intuitivi di creare rotte con versioni, middleware, name etc.. Inoltre offre funzioni per la gestione delle response, e dei transform (funzione poi utilizzata tramite l'ApiService)