# baasicRoleRouteService

Baasic Role Route Service provides Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](https://github.com/Baasic/uritemplate-js) by providing it with an object that contains URI parameters. For example `baasicRoleService` uses `baasicRoleRouteService` to obtain a part of needed routes while the other part is obtained through HAL. Route services by convention use the same function names as their corresponding services.



* * *

### baasicRoleRouteService.find() 

Parses find role route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing resource properties using the phrase or query search.- `page` - A value used to set the page size, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.


**Example**:
```js
baasicRoleRouteService.find.expand({searchQuery: "<search-phrase>"});               
```


### baasicRoleRouteService.get() 

Parses get role route which should be expanded with the role Id. Note that the role Id is the primary key of the role.


**Example**:
```js
baasicRoleRouteService.get.expand({id: "<role-id>"});               
```


### baasicRoleRouteService.create() 

Parses create role route; this URI template does not expose any additional options.


**Example**:
```js
baasicRoleRouteService.create.expand({});               
```


### baasicRoleRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicRoleRouteService.parse("route/{?embed,fields,options}").expand({embed: "<embedded-resource>"});
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

