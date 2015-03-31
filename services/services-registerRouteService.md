# baasicRegisterRouteService

Baasic Register Route Service provides Baasic route templates which can then be expanded to Baasic REST URI's through the [URI Template](https://github.com/Baasic/uritemplate-js) by providing it with an object that contains URI parameters. For example `baasicRegisterService` uses `baasicRegisterRouteService` to obtain a part of needed routes while the other part is obtained through HAL. Route services by convention use the same function names as their corresponding services.



* * *

### baasicRegisterRouteService.create() 

Parses register route, this route doesn't support any additional properties.


**Example**:
```js
baasicRegisterRouteService.create.expand({});               
```


### baasicRegisterRouteService.activate() 

Parses activation route; route should be expanded with the activationToken which uniquely identifies the user account that needs to be activated.


**Example**:
```js
baasicRegisterRouteService.activate.expand({activationToken: "<activation-token>"});               
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

