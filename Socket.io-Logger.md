```coffee
io = socket.io

log4js = require 'log4js'

logRoot = __dirname + '/../var/'

log4js.configure
  appenders: [
    {
    type: "file"
    filename: logRoot + 'socket.log'
    "maxLogSize": 20480,
    category: [ 'socket' ]
    }
    {
    type: "file"
    filename: logRoot + 'up.log'
    category: [ 'up' ]
    }
  ]

logger = log4js.getLogger("cheese")
io.set 'logger', logger
# Socket.io take over the setting log level
io.set 'log level', log4js.levels.TRACE
```