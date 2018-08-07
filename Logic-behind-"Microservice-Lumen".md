## Why use it?
**_Microservice Lumen_** allows you to start from a solid foundation to build your backend.
Using packages, services and patterns you'll be able to implement your app in an easy and
efficient way.
With this framework you can build your REST API in a few steps using artisan commands to
create the Controller, the Repository linked to the data model and the Trasformer for data display.
The microservice communicates with the outside through HTTP API calls with JWT authentication
(stateless token).
It implements base services for API controller, response and helpers.
 
![](https://github.com/FabrizioCafolla/microservice-lumen/blob/master/Microservice%20Lumen.png)
***

### Controller
`php artisan create:api_controller`

`docker-compose exec app php artisan create:api_controller` (if use docker)

Il controller verrà creato nella cartella App\v1 di default ed implementerà già le funzioni CRUD e sara fornito di tutte le estensioni necessarie. Saranno disponibili tre Servizi di base:
* **Response Service** _(App\Service\ResponseService)_ che implementa le funzioni di risposta di errore, successo e custom

`$this->response` ex.`$this->response->error("notFound");`
* **Api Service** _(App\Service\ApiService)_ che implementa di base la funzione di transform per gestire gli item, le collection e i paginate.

`$this->api`
* **Helpers Service** _(App\Service\ResponseService)_ che utilizza i traits helpers di Dingo di base

`$this->helpers`

* **Request** _(Classe Lumen)_ ti permette di gestire le request effettuate al controller relativo.

`$this->request`

### Repository

`php artisan create:repository`

`docker-compose exec app php artisan create:repository` (if use docker)

Il repository verrà creato nella cartella App\Repositories di default ed estenderà la classe astratta con già le funzioni CRUD e potrai creare al suo interno metodi appositi per la business logic, sarà già collegato al modello da te scelto in fase di creazione. Sara disponibile il Servizo di base:
* **Response Service** _(App\Service\ResponseService)_

### Transformers

`php artisan create:transformers`

`docker-compose exec app php artisan create:transformers` (if use docker)

Il transformer verrà creato nella cartella App\Transformers di default ed estenderà la classe astratta con già le funzioni per poter manipolare i dati di ritorno. Nel transformer potrai creare funzioni per includere dati correlati ai principali, e decidere se includerli o no nella risposta.

`$this->api->transform("collection", $users, new UserTransformer);` (in controller method call function api service that use transformer)


`$this->api->transform("collection", $users, new UserTransformer, [], null, ['post']);` (if include in response post of user)