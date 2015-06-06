To configure the initial levels for the specific categories use **levels** attribute of the configuration:
```
{
    "appenders": [
        {
            "type": "console",
            "layout": {
                "type": "pattern",
                "pattern": "%d %p %c - %m"
            }
        }
    ],
    "levels": {
        "[all]": "INFO",
        "category1": "ERROR",
        "category2": "DEBUG"
    }
}
```

Possible values for the levels are:

* `ALL`
* `TRACE`
* `DEBUG`
* `INFO`
* `WARN`
* `ERROR`
* `FATAL`
* `OFF`
