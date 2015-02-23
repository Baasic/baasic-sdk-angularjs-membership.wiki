# baasicPasswordRecoveryService





* * *

### baasicPasswordRecoveryService.requestReset() 

Returns a promise that is resolved once the password recovery requestReset action is completed. This initiates the password recovery process for the user.


**Example**:
```js
baasicPasswordRecoveryRouteService.requestReset({
  challengeIdentifier : "challengeIdentifier",
  challengeResponse : "challengeResponse",
  recoverUrl : "recoverUrl",
  userName : "userName"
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

Returns a promise that is resolved once the password reset action is completed. This updates the user password selection.


**Example**:
```js
baasicPasswordRecoveryRouteService.reset({
  newPassword : "newPassword",
  passwordRecoveryToken : "passwordRecoveryToken"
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

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

**Overview:** Password recovery service.


