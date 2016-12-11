The connect/express logger was added to log4js by [danbell](https://github.com/danbell). This allows connect/express servers to log using log4js. See `example-connect-logger.js`.

```javascript
var log4js = require('./lib/log4js');
var express = require('express');

log4js.configure({
 appenders: [
   { type: 'console' },
   { type: 'file', filename: 'cheese.log', category: 'cheese' }
  ]
});

var logger = log4js.getLogger('cheese');
logger.setLevel('INFO');

var app = express();
app.use(log4js.connectLogger(logger, { level: log4js.levels.INFO }));
app.get('/', function(req,res) {
  res.send('hello world');
});
app.listen(5000);
```

The log4js.connectLogger supports the passing of an options object that can be used to set the following:
- log level
- log format string (the same as the connect/express logger)
- nolog expressions (represented as a string, regexp, or array)

The options object that is passed to log4js.connectLogger supports a format string the same as the connect/express logger. For example:

```javascript
app.use(log4js.connectLogger(logger, { level: log4js.levels.INFO, format: ':method :url' }));
```

Added automatic level detection to connect-logger, depends on http status response, compatible with express 3.x and 4.x.

* http responses 3xx, level = WARN
* http responses 4xx & 5xx, level = ERROR
* else, level = INFO

```javascript
app.use(log4js.connectLogger(logger, { level: 'auto' }));
```

The log4js.connectLogger also supports a nolog option where you can specify a string, regexp, or array to omit certain log messages. Example of 1.2 below.

```javascript
app.use(log4js.connectLogger(logger, { level: 'auto', format: ':method :url', nolog: '\\.gif|\\.jpg$' }));
```

1. String
  ```
  1.1 "\\.gif"
  NOT LOGGING http://example.com/hoge.gif and http://example.com/hoge.gif?fuga
  LOGGING http://example.com/hoge.agif
  ```

  ```
  1.2 in "\\.gif|\\.jpg$"
  NOT LOGGING http://example.com/hoge.gif and http://example.com/hoge.gif?fuga and http://example.com/hoge.jpg?fuga
  LOGGING http://example.com/hoge.agif, http://example.com/hoge.ajpg and http://example.com/hoge.jpg?hoge
  ```

  ```
  1.3 in "\\.(gif|jpe?g|png)$"
  NOT LOGGING http://example.com/hoge.gif and http://example.com/hoge.jpeg
  LOGGING http://example.com/hoge.gif?uid=2 and http://example.com/hoge.jpg?pid=3
  ```

2. RegExp
  ```
  2.1 in /\.(gif|jpe?g|png)$/
  SAME AS 1.3
  ```

3. Array
  ```   
  3.1 ["\\.jpg$", "\\.png", "\\.gif"]
  SAME AS "\\.jpg|\\.png|\\.gif"
  ```