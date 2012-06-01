The multiprocess appender was added to log4js by [dbrain](https://github.com/dbrain). This allows multiple worker processes to log through a single master process, avoiding issues with rolling etc. in a clustered environment.

This was mainly created for [cluster](https://github.com/LearnBoost/cluster), but you can adapt the example to match your needs, you know, if it fits them.

```javascript
    // log4js-master.json ####
    // Will listen for connections on port and host
    {
      "appenders": [{
        "type": "logLevelFilter",
        "level": "DEBUG",
        "appender": {
          "type": "multiprocess",
          "mode": "master",
          "loggerPort": 5001,
          "loggerHost": "simonsaysdie",
          "appender": {
            "type": "file",
            "filename": "muffin.log",
            "maxLogSize": 104857600,
            "backups": 10,
            "pollInterval": 15
          }
        }
      }]
    }

    // log4js-worker.json ####
    // Will connect to master (tcp server) and send stringified log events
    {
      "appenders": [{
        "type": "logLevelFilter",
        "level": "DEBUG",
        "appender": {
          "type": "multiprocess",
          "mode": "worker",
          "loggerPort": 5001,
          "loggerHost": "simonsaysdie"
        }
      }]
    }

    // ilikebeans.js ####
    var cluster = require('cluster');
    var immaCluster = cluster('./doyoulikebeans');

    // Perform the once off configuration depending on type of cluster
    if (immaCluster.isMaster) {
      require('log4js').configure('log4js-master.json');
    } else {
      require('log4js').configure('log4js-worker.json');
    }

    // Standard cluster startup
    immaCluster
      .use(cluster.logger('run/logs'))
      .use(cluster.pidfiles('run/pids'))
      .listen(3000);
```

**Known issues:** the multiprocess clients create a new socket connection for each log message, which is quite inefficient. It can also result in log messages appearing out of order.