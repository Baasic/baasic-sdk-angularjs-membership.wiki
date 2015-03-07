# baasicRegisterRouteService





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
baasicRegisterRouteService.activate.expand({activationToken: "activationToken"});               
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

**Overview:** Register route service.


