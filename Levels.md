Levels

List of levels:

* ALL
* FATAL
* ERROR
* WARN
* INFO
* DEBUG
* TRACE
* NONE

Levels can be set through the logger itself:

```
var logger = log4js.getLogger();
logger.setLevel('WARN');
```

Or via configuration:

```
log4js.configure({
  appenders: [
    {
      type:'console',
      level:'INFO'
    }
  ]
});
```