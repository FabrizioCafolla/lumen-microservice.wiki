Le API la maggior parte delle volte richiedono un'autenticazione per rendere più sicura la comunicazione con il client e per permettere di restituire solo le informazioni pertinenti alla richiesta.

E' stato scelto il metodo di autenticazione JWT utilizzando il package [`tymon/jwt-auth`](https://github.com/tymondesigns/jwt-auth) uno dei più noti sul mercato. La configurazione è stata implementata e sono già disponibili le rotte e l'api controller per:

login
`/api/auth/login`

register
`/api/auth/register`

**routes/web.php**

`$api->post('auth/login', 'App\Api\v1\AuthController@authenticate');`

`$api->post('auth/register', 'App\Api\v1\AuthController@register');`

Per quanto riguarda la restrizione d'accesso alle rotte è disponibile di default il middleware `api.auth`. E' possibile utilizzare `api.jwt` come middleware personalizzabile dove potrai gestire al meglio le reqeust sulle rotte modificando il `App\Http\Middleware\JwtMiddleware`.

Se si vogliono proteggere i controller attraverso la funzione `__construct()` basta inserire al suo interno `$this->middleware('api.auth');` o se implementato `api.jwt`.

**AuthController**

E' il controller che permette di gestire l'autenticazione, di default ha tre metodi `authenticate` `register` `getAuthenticatedUser`, ma potrai aggiungere metodi personalizzati se necessari. Viene utilizzato `AuthService` per richiamare le funzioni necessarie all'autenticazione e al recupero delle informazione dal token JWT.

**AuthService**

E' il servizio di riferimento per l'auth che implementa i metodi  `authenticate` `register` `getAuthenticatedUser` richiamati dall'AuthController. Questo servizio è per l'autenticazione degli utenti ed estende la classe astratta che fornisce metodi e proprietà base che servono per l'auth. Se necessitate di nuove funzioni che riguardano l'autenticazione è buona regola inserirle in questo file e richiamare la funzione nel AuthController (invece scriverla direttamente lì).

_Se necessitate di un nuovo servizio di autenticazione basterà estendere AuthAbstractService e utilizzare il modello dati di riferimento._
