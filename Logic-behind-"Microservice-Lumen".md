## Microservice Lumen, cos'è?
E' un micro servizio per la gestione delle REST API. Uno starter pack per sviluppare la tua applicazione backend partendo da una base solida. Il suo utilizzo principale è ovviamente orientato alla creazione di API per la gestione di un qualsiasi servizio di forntend, inoltre, è predisposto per la gestione di applicazioni microservice oriented questo vuol dire che con gli strumenti che sono messi a tua disposizione è facile implementare microservizi e creare i relativi docker container da caricare su DockerHub, Amazon ECR, Google e Azure Container Registry, per poi essere pronti all'uso con servizi come Amazon ECS, Google Kubernetes Engine etc..  

### Perchè utilizzarlo?
Semplice, grazie ai servizi implementati tra cui: 
Docker e docker-compose per la gestione dei container in ambiente di produzione o di sviluppo; 
Servizi per gestire al meglio Response, ACL, Log e Cache;
Servizio di autenticazione JWT con annessi metodi di gestione dell'utente; 
Configurazione del kernel e del caricamento dell'applicazione.

![](https://github.com/FabrizioCafolla/microservice-lumen/blob/master/.github/Microservice%20Lumen.png)
***

### Controller
`php artisan create:api_controller`

`docker-compose exec app php artisan create:api_controller` (if use docker)

The controller will be created in the default folder App\v1  and will already feature CRUD functions and
all needed extensions. There will be three base Services available:
* **Response Service** _(App\Service\ResponseService)_  that implements error, success and custom response functions

`$this->response` ex.`$this->response->error("notFound");`
* **Api Service** _(App\Service\ApiService)_  that implements out of the box transform function to handle items, collections and paginates.

`$this->api`
* **Helpers Service** _(App\Service\ResponseService)_ that uses Dingo's base traits helpers

`$this->helpers`

* **Request** _(Classe Lumen)_ that allows you to handle requests done to the relative controller

`$this->request`

### Repository

`php artisan create:repository`

`docker-compose exec app php artisan create:repository` (if use docker)

The repository will be created in the default App\Repositories folder and will extend the abstract class with
CRUD functions already in place, and you can create specific methods for business logic in it, and
will be linked to the model choosen at building phase from you. There will be available the base
Service:
* **Response Service** _(App\Service\ResponseService)_

### Transformers

`php artisan create:transformers`

`docker-compose exec app php artisan create:transformers` (if use docker)

The transformer will be created in the deafult App\Transformers folder and will extend the abstract class with
methods to manipulate returning data. Inside it you can create functions to include data linked to
primary ones and decide to include them or not inside the response.

`$this->api->transform("collection", $users, new UserTransformer);` (in controller method call function api service that use transformer)


`$this->api->transform("collection", $users, new UserTransformer, [], null, ['post']);` (if include in response post of user)