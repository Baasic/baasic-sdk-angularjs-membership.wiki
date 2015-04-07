# baasicPasswordRecoveryService

Baasic Password Recovery Service provides an easy way to consume Baasic application password recovery features. In order to obtain a needed routes `baasicPasswordRecoveryService` uses `baasicPasswordRecoveryRouteService`.



* * *

### baasicPasswordRecoveryService.routeService() 

Provides direct access to `baasicPasswordRecoveryRouteService`.


**Example**:
```js
baasicPasswordRecoveryService.routeService.get.expand(expandObject);
```


### baasicPasswordRecoveryService.requestReset() 

Returns a promise that is resolved once the password recovery requestReset action is completed. This action initiates the password recovery process for the user.


**Example**:
```js
baasicPasswordRecoveryService.requestReset({
  challengeIdentifier : '<challenge-identifier>',
  challengeResponse : '<challenge-response>',
  recoverUrl : '<recover-url>',
  username : '<username>'
})
.success(function () {
  // perform success action here
})
.error(function (data) {
  // perform error handling here
})
.finally (function () {});				
```


### baasicPasswordRecoveryService.reset() 

Returns a promise that is resolved once the password reset action is completed. This updates user's password selection.

Deprecated: true


**Example**:
```js
baasicPasswordRecoveryService.reset({
  newPassword : '<new-password>',
  passwordRecoveryToken : '<password-recovery-token>'
})
.success(function () {
  // perform success action here
})
.error(function (data) {
  // perform error handling here
})
.finally (function () {});				
```



* * *

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

