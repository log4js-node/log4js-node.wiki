This appender will log to a file, moving old log messages to timestamped files according to a specified pattern. For example, if log4js was configured with the following json file:

    { "appenders": [ {
        "type": "dateFile",
        "filename": "blah.log",
        "pattern": "-yyyy-MM-dd",
        "alwaysIncludePattern": true
      } ]
    }

Then initial logging would create a file called "blah.log". At midnight, the current "blah.log" file would be renamed to "blah.log-2012-09-26" (for example), and a new "blah.log" file created.

The following strings are recognised in the pattern:
* yyyy - the full year, use yy for just the last two digits
* MM - the month
* dd - the day of the month
* hh - the hour of the day (24-hour clock)
* mm - the minute of the hour
* ss - seconds
* SSS - milliseconds (although I'm not sure you'd want to roll your logs every millisecond)
* O - timezone (capital letter o)

Note that a new file is started whenever the pattern for the current log entry differs from that of the previous log entry. 