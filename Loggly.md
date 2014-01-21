Sends logging events to Loggly using the [node-loggly](https://github.com/nodejitsu/node-loggly) module.

Options:
* `token` - Loggly customer token - https://www.loggly.com/docs/api-sending-data/ ,
* `subdomain` - Loggly customer subdomain (use *abc* for abs.loggly.com),
* `tags` - an array of strings to help segment your data & narrow down search results in Loggly,

Example configuration:
```json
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