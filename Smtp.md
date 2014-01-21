Sends logging events using e-mail (various transports). Uses [andris9/Nodemailer](https://github.com/andris9/Nodemailer) module.

Options:
* `recipients` - comma separated list of email recipients,
* `sender` - sender of all emails (defaults to transport user),
* `subject` - subject of all email messages (defaults to first event's message),
* `sendInterval` - the time in seconds between sending attempts (defaults to 0); all events are buffered and sent in one email during this time; if 0 then every event sends an email
* `transport` - e-mail transport; see [andris9/Nodemailer](https://github.com/andris9/Nodemailer) documentation for list of available transports.

Example configuration:
```json
{ "appenders": [
    {
        "type": "smtp",
        "recipients": "foo@bar.com",
        "sendInterval": 60,
        "transport": "SMTP",
        "SMTP": {
            "host": "smtp.gmail.com",
            "secureConnection": true,
            "port": 465,
            "auth": {
                "user": "foo@bar.com",
                "pass": "bar_foo"
            }
        }
    }
] }
```

By default this appender uses the ObjectLayout. It's a new layout that is primarly used for Loggly where it doesn't make sense to format a log line, because Loggly indexes the values of all properties of the object.