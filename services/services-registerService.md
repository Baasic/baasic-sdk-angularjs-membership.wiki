# baasicRegisterService

Baasic Register Service provides an easy way to consume Baasic application registration features.



* * *

### baasicRegisterService.create() 

Returns a promise that is resolved once the register create has been performed. Success response returns the created user resource.


**Example**:
```js
baasicRegisterService.create({
  activationUrl : "<activation-url>",
  challengeIdentifier : "<challenge-identifier>",
  challengeResponse : "<challenge-response>",
  confirmPassword : "<confirm-password>",
  email : "<email>",
  password : "<password>",
  userName : ">userName>"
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

Returns a promise that is resolved once the acount activation action has been performed.


**Example**:
```js
baasicRegisterService.activate({
  activationToken : "<activation-token>"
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

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

