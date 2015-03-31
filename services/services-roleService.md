# baasicRoleService

Baasic Role Service provides an easy way to consume Baasic application user role features.



* * *

### baasicRoleService.routeService() 

Provides direct access to `baasicRoleRouteService`.


**Example**:
```js
baasicRoleService.routeService.get.expand(expandObject);
```


### baasicRoleService.find() 

Returns a promise that is resolved once the find action has been performed. Success response returns a list of role resources matching the given criteria.


**Example**:
```js
baasicRoleService.find({
  pageNumber : 1,
  pageSize : 10,
  orderBy : "<name>",
  orderDirection : "<desc>",
  search : "<search-phrase>"
})
.success(function (collection) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});    
```


### baasicRoleService.get() 

Returns a promise that is resolved once the get action has been performed. Success response returns the specified role resource.


**Example**:
```js
baasicRoleService.get("<role-id>")
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicRoleService.create() 

Returns a promise that is resolved once the create action has been performed, this action creates a role.


**Example**:
```js
baasicRoleService.create({
  description : "<description>",
  name : "<name>"
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicRoleService.update() 

Returns a promise that is resolved once the update role action has been performed, this action updates a role. This function doesn't use `baasicRoleRouteService` for obtaining route templates, however `update` route can be obtained from role resource (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(roleObject);
var uri = params["model"].links('put').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
existingResource.name = "<new-name>";
baasicRoleService.update(existingResource)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicRoleService.remove() 

Returns a promise that is resolved once the remove role action has been performed. This action removes a role from the system, if completed successfully. This function doesn't use `baasicRoleRouteService` for obtaining route templates, however `remove` route can be obtained from role resource (HAL enabled) objects like this:
```
var params = baasicApiService.removeParams(roleObject);
var uri = params["model"].links('delete').href;
```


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

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

