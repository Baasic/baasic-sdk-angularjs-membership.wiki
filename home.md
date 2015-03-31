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

### baasicUserService

Baasic User Service provides an easy way to consume Baasic User features.

Here are a few examples on how to use the `baasicUserService`:

```javascript
var userName = "some_username";
baasicUserService.exists(userName)
    .success(function(data) {
        // data variable contains a boolean value (user exists / does not exist)
    });
```

```javascript
var options = { searchQuery: "<search-phrase>", page: 4, rpp: 3 };
baasicUserService.find(options)
    .success(function(data) {
        // data variable contains a collection of user objects that match the filtering parameters
    });
```

For more information please visit [userService](services-userService) documentation.

### baasicRegisterService

Baasic Register Service provides an easy way to consume Baasic application registration features.

`registerService` is used in the same way as the `userService`.

For more information please visit [registerService](services-registerService) documentation.

### baasicLoginService

Baasic Register Service provides an easy way to consume Baasic application registration features.

`baasicLoginService` is used in the same way as the `baasicUserService`.

For more information please visit [loginService](services-loginService) documentation.

### baasicRoleService

Baasic Role Service provides an easy way to consume Baasic application user role features.

`baasicRoleService` is used in the same way as the `baasicUserService`.

For more information please visit [roleService](services-roleService) documentation.

### baasicPasswordRecoveryService

Baasic PasswordRecovery Service provides an easy way to consume Baasic application password recovery features.

* `requestReset` - Creates a password reset request
* `reset` - Resets a password
* `routeService` - Provides direct access to `baasicPasswordRecoveryRouteService`

`baasicPasswordRecoveryService` is used in the same way as the `baasicUserService`.

### Route Services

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
var params = { searchQuery: "<search-phrase>", page: 4, rpp: 3 };
var uri = baasicUserRouteService.find.expand(params);
// uri will yield "/users/?searchQuery=<search-phrase>&page=4&rpp=3"
```