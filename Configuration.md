**_Microservice Lumen_** implements various packages for managing different areas. The `.env` is a very
important file that contains configurations of used packages.

**app/bootstrap.php**

Is predisposed to register Service Providers that allow to use every Microservice Lumen's
functionality

Dingo's service registration + JWT for routes auth 
`$app->register(App\Providers\AuthServiceProvider::class);`

JWT package provider
`$app->register(Tymon\JWTAuth\Providers\LumenServiceProvider::class);`

Filesystem usage provider
`$app->register(Illuminate\Filesystem\FilesystemServiceProvider::class);`

Dingo package provider
`$app->register(Dingo\Api\Provider\LumenServiceProvider::class);`

Microservice Lumen base services registration
`$app->register(App\Providers\AppServiceProvider::class);`

**Important**:  if you have to add new services, add them into `AppServiceProvider`, unless there is a need for a logic
split. 

Furthermore imports needed configurations to make the system functional and middleware registration.

**routes/web.php**

Route management is delegated to [dingo/api](https://github.com/dingo/api) packet that allows through intuitive modules to create
versioned routes, middleware, names etc.. In addition it offers functions for response handling,
and transform (function then used through ApiService)

**app/Helpers/Alias**

This file contains aliases for managing class Facades and is loaded by `compose.json` into the pre-autoload