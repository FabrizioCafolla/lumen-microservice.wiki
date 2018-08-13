Roles and permissions are ready for use because the [`spatie/laravel-permission`](https://github.com/spatie/laravel-permission) package has already been configured, and two ACL services have been created, to simplify and divide access logics.

### AdminACLService

AdminACL is the service that takes care of the ACL for admin and therefore the possibility of implementing methods for the creation in the db of new roles and permissions. In this service you can put all the necessary methods for the ACL management of the backend of your app, thus easing the controller used for the admin routes.

It is advisable to instantiate this service only in controllers that can be used by users who have the role to perform delicate back-end operations

### ACLService

ACLService is the service that allows you to manage the roles: assigning, removing or adding to the users the roles or permissions required. With this service you can use the basic functions of the package (instantiated in the variables) or you can implement ad-hoc methods for the management of ACLs thus providing your app with total control over roles and permissions

`$this->acl = app('ACLService');`

Example use of the method for the assignment to a user of roles and permissions (function created in ACLService)

`$this->acl->assignACL($user,'user','read write publish');` 


_**ACLAbstract** is the abstract class that is extended by ACL services. In this class the classes provided by the laravel-permissions package are instantiated and the response service is used._

### Middleware

[Middleware role and permissions](https://github.com/spatie/laravel-permission#using-a-middleware) used official guide