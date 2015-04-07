# baasicPasswordRecoveryRouteService

Baasic Password Recovery Route Service provides Baasic route templates which can be expanded to Baasic REST URIs. Various services can use Baasic Password Recovery Route Service to obtain a needed routes while other routes will be obtained through HAL. By convention, all route services use the same function names as their corresponding services.



* * *

### baasicPasswordRecoveryRouteService.passwordRecovery() 

Parses recover-password route, recover-password route doesn't expose any additional properties.


**Example**:
```js
baasicPasswordRecoveryRouteService.passwordRecovery.expand({});               
```


### baasicPasswordRecoveryRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [GitHub](https://github.com/Baasic/uritemplate-js) page.

Deprecated: true


**Example**:
```js
baasicPasswordRecoveryRouteService.parse('<route>/{?embed,fields,options}').expand({embed: '<embedded-resource>'});
```



* * *

*(c) 2015 Mono*

**Author:** Mono

**License:** MIT 

