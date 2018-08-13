_**Microservice Lumen's**_ base services are registered into AppServiceProvider which is registered
into `bootstrap.php` file by default.

### ApiService
It is the service used by ApiControllers fo managing functions related with APIs, implements the
transform function by default which enables you to manipulate data through transformers.
Into this base service you can inject every api's related functions that can be useful for your app.

### ResponseService
The response service implements JSON standard response functions, with three default methods `success` `error` `custom` that allow you to respond in an homogeneous way in every part of the system.
You can add other custom response methods for every need.

### HelpersService
Service that provides Dingo's helpers by default, but of course, all those methods and properties
that are useful for the app you are implementing can be added.
 
### AuthService
User authentication service, implements login and registration functions using the UserRepository
and [JWT auth](https://jwt.io/introduction/) for authenticating HTTP calls with a token which contains needed informations.