Le API la maggior parte delle volte richiedono un'autenticazione per rendere più sicura la comunicazione con il client e per permettere di restituire solo le informazioni pertinenti alla richiesta.

E' stato scelto il metodo di autenticazione JWT utilizzando il package [`tymon/jwt-auth`](https://github.com/tymondesigns/jwt-auth) uno dei più noti sul mercato. La configurazione è stata implementata e sono già disponibili le rotte e l'api controller per:

login
`/api/auth/login`

register
`/api/auth/register`

file **routes/web.php**

`$api->post('auth/login', 'App\Api\v1\AuthController@authenticate');`

`$api->post('auth/register', 'App\Api\v1\AuthController@register');`

Per quanto riguarda la restrizione d'accesso alle rotte è disponibile di default il middleware `api.auth`. E' possibile decommentare nel file `bootstrap.php` il il commando `$app->routeMiddleware` questo ti permetterà di utilizzare `api.jwt` come middleware e potrai personalizzare il file `App\Http\Middleware\JwtMiddleware` per gestire al meglio le rotte.

Se si vogliono proteggere i controller attraverso la funzione `__construct()` basta inserire al suo interno `$this->middleware('api.auth');` o se abilitato `api.jwt`.

file **AuthController**

E' il controller che permette di gestire l'autenticazione, di default ha due metodi `login` e `register`, ma potrai aggiungere metodi personalizzati. Vieni utilizzato `AuthService` per implementare le funzioni necessarie all'autenticazione e al recupero delle informazione dal token JWT.

file **AuthService**

E' il servizio di riferimento per il l'auth e permette ti effettuare le operazioni necessarie attraverso le classi del pachetto `tymon/jwt-auth` e il repository dell'utente. Se devi aggiungere metodi per la gestione del token relativi all'autenticazione li dovresti inserire in questo file e poi richiamare nel `AuthController`

