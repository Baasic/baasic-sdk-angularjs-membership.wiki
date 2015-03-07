# baasicLoginRouteService





* * *

### baasicLoginRouteService.login() 

Parses login route which can be expanded with additional options. Supported items are: - `type` - A Login Type which defines how the user authenticates into the system. Supported values are: "oauth" and "forms".- `options` - Comma separated list of options used to setup authentication token with cookie session. Supported values are: "session" and "sliding".


**Example**:
```js
baasicLoginRouteService.login.expand({options: 'sliding', type: 'oauth'});               
```


### baasicLoginRouteService.parse() 

Parses and expands URI templates based on [RFC6570](http://tools.ietf.org/html/rfc6570) specifications. For more information please visit the project [github](https://github.com/Baasic/uritemplate-js) page.


**Example**:
```js
baasicLoginRouteService.parse("route/{?embed,fields,options}").expand({embed: "embeddedResource"});
```



* * *

*(c) 2015 Mono-Software*

**Author:** Mono-Software

**License:** MIT 

**Overview:** Login route service.


