Sends logging events to Loggly using the [node-loggly](https://github.com/nodejitsu/node-loggly) module.

Options:
* `token` - Loggly customer token - https://www.loggly.com/docs/api-sending-data/ ,
* `subdomain` - Loggly customer subdomain (use *abc* for abc.loggly.com),
* `tags` - an array of strings to help segment your data & narrow down search results in Loggly,

Example configuration:
```javascript
{ "appenders": [
    {
      type      : "loggly",
      token     : "12345678-1234-1234-1234-123456789abc",
      subdomain : "abc",
      tags      : ["test"],
      category  : "cheese"
    }
] }
```

By default this appender uses the ObjectLayout. It's a new layout that is primarly used for Loggly where it doesn't make sense to format a log line, because Loggly indexes the values of all properties of the object.

##Usage
```javascript
var log4js = require('log4js');

log4js.configure({
  "appenders": [
    {
      type      : "console",
      category  : "test"
    },
    {
      type      : "loggly",
      token     : "0e0900dd-e603-4c0e-8c67-c1e34265accf",
      subdomain : "leadstoloyals",
      tags      : ["test"],
      category  : "cheese"
    }
  ]
});

var logger = log4js.getLogger("cheese");
logger.info("Test log message info");
logger.debug("Test log message debug");
logger.error("Test log message error");
```
