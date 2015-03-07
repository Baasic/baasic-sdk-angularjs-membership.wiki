# baasicPasswordRecoveryRouteService





* * *

### baasicPasswordRecoveryRouteService.passwordRecovery() 

Parses recover-password route, recover-password route doesn't expose any additional properties.


**Example**:
```js
baasicPasswordRecoveryRouteService.passwordRecovery.expand({});               
```


### baasicPasswordRecoveryRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [github](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicPasswordRecoveryRouteService.parse("route/{?embed,fields,options}").expand({embed: "embeddedResource"});
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

**Overview:** Password recovery route service.


