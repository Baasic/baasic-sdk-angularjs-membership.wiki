# baasicRoleRouteService





* * *

### baasicRoleRouteService.find() 

Parses find role route which can be expanded with additional options. Supported items are: - `searchQuery` - A string referencing resource properties using the phrase or query search.- `page` - A value used to set the page size, i.e. to retrieve certain resource subset from the storage.- `rpp` - A value used to limit the size of result set per page.- `sort` - A string used to set the role property to sort the result collection by.


**Example**:
```js
baasicRoleRouteService.find.expand({searchQuery: "searchTerm"});               
```


### baasicRoleRouteService.get() 

Parses get role route which should be expanded with the role Id. Note that the role Id is the primary key of the role.


**Example**:
```js
baasicRoleRouteService.get.expand({id: "uniqueID"});               
```


### baasicRoleRouteService.create() 

Parses create role route; this URI template does not expose any additional options.


**Example**:
```js
baasicRoleRouteService.create.expand({});               
```


### baasicRoleRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [github](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicRoleRouteService.parse("route/{?embed,fields,options}").expand({embed: "embeddedResource"});
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

**Overview:** Role route service.


