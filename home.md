## Membership Module

Baasic AngularJS Membership services and their functions can be found bellow. For further details please check the [API documentation](../../../baasic-rest-api/wiki)

### SDK Documentation
* [Baasic App. Settings SDK Documentation](../../../baasic-sdk-angularjs-app-settings/wiki)
* [Baasic Articles SDK Documentation](../../../baasic-sdk-angularjs-articles/wiki)
* [Baasic Core SDK Documentation](../../../baasic-sdk-angularjs-core/wiki)
* [Baasic Dynamic Resource SDK Documentation](../../../baasic-sdk-angularjs-dynamic-resource/wiki)
* [Baasic Key Value SDK Documentation](../../../baasic-sdk-angularjs-key-value/wiki)
* [Baasic Security SDK Documentation](../../../baasic-sdk-angularjs-security/wiki)
* [Baasic Value Set SDK Documentation](../../../baasic-sdk-angularjs-value-set/wiki)

#### baasicUserService

Baasic User Service provides an easy way to consume Baasic User features.

* `exists` - Checks if user exists in the application
* `get` - Gets user
* `find` - Finds users by given criteria
* `create` - Creates a new user
* `update` - Updates a user
* `remove` - Removes a user
* `lock` - Locks a user account
* `unlock` - Unlocks a user account
* `approve` - This action marks the user resource as approved in the system.
* `disapprove` - This action marks the user resource as not approved in the system
* `changePassword` - Changes users password
* `routeService` - Provides direct access to `baasicUserRouteService`

Here are a few examples on how to use the `baasicUserService`:

```javascript
var userName = "some_username";
baasicUserService.exists(userName)
    .success(function(data) {
        // data variable contains a boolean value (user exists / does not exist)
    });
```

```javascript
var options = { searchQuery: "myQuery", page: 4, rpp: 3 };
baasicUserService.find(options)
    .success(function(data) {
        // data variable contains a collection of user objects that match the filtering parameters
    });
```

#### baasicRegisterService

Baasic Register Service provides an easy way to consume Baasic application registration features.

* `create` - Creates a user
* `activate` - Activates a user account
* `routeService` - Provides direct access to `baasicRegisterRouteService`

`registerService` is used in the same way as the `userService`.

#### baasicLoginService

Baasic Register Service provides an easy way to consume Baasic application registration features.

* `login` - Logs user into the application
* `logout` - Logs user out of the application
* `loadUserData` - This action retrives the account information of the currently logged in user
* `routeService` - Provides direct access to `baasicLoginRouteService`

`baasicLoginService` is used in the same way as the `baasicUserService`.

#### baasicRoleService

Baasic Role Service provides an easy way to consume Baasic application user role features.

* `get` - Gets a role object
* `find` - Finds role objects by given criteria
* `create` - Creates a role
* `update` - Updates a role
* `remove` - Removes a role
* `routeService` - Provides direct access to `baasicRoleRouteService`

`baasicRoleService` is used in the same way as the `baasicUserService`.

#### baasicPasswordRecoveryService

Baasic PasswordRecovery Service provides an easy way to consume Baasic application password recovery features.

* `requestReset` - Creates a password reset request
* `reset` - Resets a password
* `routeService` - Provides direct access to `baasicPasswordRecoveryRouteService`

`baasicPasswordRecoveryService` is used in the same way as the `baasicUserService`.

#### Route Services

Baasic Membership Route Services (`baasicUserRouteService`, `baasicRegisterRouteService`, `baasicLoginRouteService`, `baasicRoleRouteService`, `baasicPasswordRecoveryRouteService`) provide Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](../../../uritemplate-js) by providing it with an object that contains URI parameters. For example `baasicUserService` uses `baasicUserRouteService` to obtain a part of needed routes while the other part is obtained through HAL. Route services by convention use the same function names as their corresponding services.

* __baasicUserRouteService__
 * `exists`, `get`, `find`, `create`, `changePassword`
 * `parse` - Provides direct access to the `uriTemplateService`

* __baasicRegisterRouteService__
 * `create`, `activate`

* __baasicLoginRouteService__
 * `login`
 * `parse` - Provides direct access to the `uriTemplateService`

* __baasicRoleRouteService__
 * `get`, `find`, `create`
 * `parse` - Provides direct access to the `uriTemplateService`

* __baasicPasswordRecoveryRouteService__
 * `passwordRecovery`
 * `parse` - Provides direct access to the `uriTemplateService`

URI templates can be expanded manually like this:

```javascript
var params = { searchQuery: "myQuery", page: 4, rpp: 3 };
var uri = baasicUserRouteService.find.expand(params);
// uri will yield "/users/?searchQuery=<search-phrase>&page=4&rpp=3"
```