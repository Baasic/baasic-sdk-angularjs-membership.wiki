# baasicRoleService

Baasic Role Service provides an easy way to consume Baasic application user role features.



* * *

### baasicRoleService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of role resources.


**Example**:
```js
baasicRoleService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : "name",
  orderDirection : "desc",
  search : "searchTerm"
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicRoleService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the role resource.


**Example**:
```js
baasicRoleService.get("uniqueID")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicRoleService.create() 

Returns a promise that is resolved once the create action has been performed. Success response returns the requested role resource.


**Example**:
```js
baasicRoleService.create({
  description : "role description",
  name : "role name"
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicRoleService.update() 

Returns a promise that is resolved once the update role action has been performed.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.name = "updated role name";
baasicRoleService.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicRoleService.remove() 

Returns a promise that is resolved once the remove role action has been performed. If the action is successfully completed the role resource is permanently removed from the system.


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicRoleService.remove(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

