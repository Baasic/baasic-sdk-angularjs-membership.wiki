# baasicRegisterRouteService

Baasic Register Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Register Route Service to obtain a needed routes while other routes will be obtained through HAL. By convention, all route services use the same function names as their corresponding services.



* * *

### baasicRegisterRouteService.create() 

Parses register route, this route doesn't support any additional properties.


**Example**:
```js
baasicRegisterRouteService.create.expand({});               
```


### baasicRegisterRouteService.activate() 

Parses activation route; route should be expanded with the activationToken which uniquely identifies the user account that needs to be activated.

Deprecated: true


**Example**:
```js
baasicRegisterRouteService.activate.expand({activationToken: '<activation-token>'});               
```



* * *

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

