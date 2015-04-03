# baasicRoleService

Baasic Role Service provides an easy way to consume Baasic application user role features. In order to obtain a needed routes `baasicRoleService` uses `baasicRoleRouteService`.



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
  orderBy : '<name>',
  orderDirection : '<asc|desc>',
  search : '<search-phrase>'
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
baasicRoleService.get('<role-id>')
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
  description : '<description>',
  name : '<name>'
})
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicRoleService.update() 

Returns a promise that is resolved once the update role action has been performed, this action updates a role. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicRoleService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(role);
var uri = params['model'].links('put').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.
role.name = '<new-name>';
baasicRoleService.update(role)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});
```


### baasicRoleService.remove() 

Returns a promise that is resolved once the remove role action has been performed. This action removes a role from the system, if completed successfully. This route uses HAL enabled objects to obtain routes and therefore it doesn't use `baasicRoleService` route template, here is an example of how a route can be obtained from HAL enabled objects:
```
var params = baasicApiService.removeParams(role);
var uri = params['model'].links('delete').href;
```


**Example**:
```js
// Existing resource is a resource previously fetched using get action.				 
baasicRoleService.remove(role)
.success(function (data) {
  // perform success action here
})
.error(function (response, status, headers, config) {
  // perform error handling here
});		
```



* * *

**Notes:**
 - Refer to the [REST API documentation](https:&#x2F;&#x2F;github.com&#x2F;Baasic&#x2F;baasic-rest-api&#x2F;wiki) for detailed information about Baasic REST API end-points.
 - All end-point objects are transformed by the associated route service.

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

