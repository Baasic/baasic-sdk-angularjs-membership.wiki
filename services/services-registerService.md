# baasicRegisterService

Baasic Register Service provides an easy way to consume Baasic application registration features. In order to obtain a needed routes `baasicRegisterService` uses `baasicRegisterRouteService`.



* * *

### baasicRegisterService.routeService() 

Provides direct access to `baasicRegisterRouteService`.


**Example**:
```js
baasicRegisterService.routeService.get.expand(expandObject);
```


### baasicRegisterService.create() 

Returns a promise that is resolved once the register create has been performed. This action will create a new user if completed successfully. Created user is not approved immediately, instead an activation e-mail is sent to the user.


**Example**:
```js
baasicRegisterService.create({
  activationUrl : '<activation-url>',
  challengeIdentifier : '<challenge-identifier>',
  challengeResponse : '<challenge-response>',
  confirmPassword : '<confirm-password>',
  email : '<email>',
  password : '<password>',
  username : '<username>'
})
.success(function (data) {
  // perform success actions here
})
.error(function (data, status) {
  // perform error handling here
})
.finally (function () {});
```


### baasicRegisterService.activate() 

Returns a promise that is resolved once the account activation action has been performed; this action activates a user account.

Deprecated: true


**Example**:
```js
baasicRegisterService.activate({
  activationToken : '<activation-token>'
})
.success(function (data) {
  // perform success actions here
})
.error(function (data, status) {
  // perform error handling here
})
.finally (function () {});
```



* * *

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

