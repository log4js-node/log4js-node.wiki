Levels

List of levels:

* ALL
* FATAL
* ERROR
* WARN
* INFO
* DEBUG
* TRACE
* OFF

Levels can be set through configuration:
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

Or via code:

```
var logger = log4js.getLogger();
logger.setLevel('INFO');
//or equivalent to above:
logger.setLevel(log4js.levels.INFO); 
```

