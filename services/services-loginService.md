# baasicLoginService

Baasic Register Service provides an easy way to consume Baasic application registration features.



* * *

### baasicLoginService.login() 

Returns a promise that is resolved once the login action has been performed. Success response returns the token resource.


**Example**:
```js
baasicLoginService.login({
  userName : "<userName>",
  password : "<password>",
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

Returns a promise that is resolved once the loadUserData action has been performed. This action retrives the account information of the currently logged in user.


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

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

