# baasicLoginService

Baasic Register Service provides an easy way to consume Baasic application registration features. In order to obtain a needed routes `baasicLoginService` uses `baasicLoginRouteService`.



* * *

### baasicLoginService.routeService() 

Provides direct access to `baasicLoginRouteService`.


**Example**:
```js
baasicLoginService.routeService.get.expand(expandObject);
```


### baasicLoginService.login() 

Returns a promise that is resolved once the login action has been performed. This action logs user into the application and success response returns the token resource.


**Example**:
```js
baasicLoginService.login({
  username : '<username>',
  password : '<password>',
  options : ['session', 'sliding']
})
.success(function (data) {
  // perform success actions here
})
.error(function (data, status) {
  // perform error handling here
})
.finally (function () {});       
```


### baasicLoginService.loadUserData() 

Returns a promise that is resolved once the loadUserData action has been performed. This action retrieves the account information of the currently logged in user.


**Example**:
```js
baasicLoginService.loadUserData()
.success(function (data) {
  // perform success actions here
})
.error(function (data) {
  // perform error handling here
})
.finally (function () {});				
```


### baasicLoginService.logout() 

Returns a promise that is resolved once the logout action has been performed. This action invalidates user token logging the user out of the system.


**Example**:
```js
var token = baasicAuthorizationService.getAccessToken();
baasicLoginService.logout(token.access_token, token.token_type)
.error(function (data) {
  // perform error handling here
})
.finally (function () {});				
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https:&#x2F;&#x2F;github.com&#x2F;Baasic&#x2F;baasic-rest-api&#x2F;wiki) for detailed information about available Baasic REST API end-points.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

