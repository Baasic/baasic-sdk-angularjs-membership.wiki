# baasicUserService

Baasic User Service provides an easy way to consume Baasic User features.



* * *

### baasicUserService.exists() 

Returns a promise that is resolved once the exists action has been performed. The action checks the availability of a desired Username.


**Example**:
```js
baasicUserService.exists("<userName-to-check>")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});  
```


### baasicUserService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of user resources.


**Example**:
```js
baasicUserService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : "username",
  orderDirection : "desc",
  search : "<search-phrase>"
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicUserService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the user resource.


**Example**:
```js
baasicUserService.get({
  userName : "<userName>",
  embed : "<embedded-resource>"
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicUserService.create() 

Returns a promise that is resolved once the create user action has been performed. Success response returns the created user resource.


**Example**:
```js
baasicUserService.create({
  confirmPassword : "<password>",
  email : "<email>",
  password : "<password>",
  sendEmailNotification : true,
  userName : "<username>",
  roles: ["<role-name>"],
  additionalProperty: "<additionalProperty>"  
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicUserService.update() 

Returns a promise that is resolved once the update user action has been performed.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.roles = ["<role-name>", "<new-role-name>"];
existingResource.email = "<new-email>";
baasicUserService.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicUserService.remove() 

Returns a promise that is resolved once the remove user action has been performed. If the action is successfully completed the user resource is permanently removed from the system.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicUserService.remove(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicUserService.unlock() 

Returns a promise that is resolved once the unlock user action has been performed. This action will unlock the user resource which was previously locked either manually or automatically by the system.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicUserService.unlock(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicUserService.lock() 

Returns a promise that is resolved once the lock user action has been performed. This action will lock the user resource out of the system.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicUserService.lock(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicUserService.approve() 

Returns a promise that is resolved once the approve user action has been performed. This action will mark the user resource as approved in the system.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicUserService.lock(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicUserService.disapprove() 

Returns a promise that is resolved once the disapprove user action has been performed. This action will mark the user resource as not approved in the system.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicUserService.lock(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```


### baasicUserService.changePassword() 

Returns a promise that is resolved once the changePassword action has been performed. This action will update the user's password selection.


**Example**:
```js
baasicUserService.changePassword("<username>", {
  newPassword : "<new-password>",
  sendMailNotification : false
})
.success(function () {
  // perform success action here
})
.error(function (data, status, headers, config) {
  // perform error handling here
})
.finally (function () {});
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

