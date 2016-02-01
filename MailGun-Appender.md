Sends logging events using e-mail through the [Mailgun API](https://documentation.mailgun.com/api_reference.html).

### Dependencies
The appender relies on ["mailgun-js"](https://github.com/1lobby/mailgun-js) to send the emails. Note that it is not included on the log4js package.json, so if you intend to use this appender you should install it.

`npm install mailgun-js`

### Usage

Options
* `recipient` - email recipients, (by the moment only accepts one recipient)  
* `sender` - sender email  
* `subject` - subject of email message  
* `apiKey` - Mailgun Private API Key  
* `domain` - You sending domain (eg: yourdomain.com)

Example using simple configuration

```javascript
log4js.configure({

      appenders: [
          {
                  type: 'mailgun',
                  apikey: MAILGUNAPIKEY,
                  domain: YOURDOMAIN,
                  from: 'sender@domain.com',
                  to: 'recipient@domain.com',
                  subject: 'Some Subject'  
          }
      ]);
```

Example using error level filtering

```javascript
log4js.configure({

      appenders: [
          {
              type: 'logLevelFilter',
              level: 'ERROR',
              maxLevel: 'FATAL',
              appender: {
                  type: 'mailgun',
                  apikey: MAILGUNAPIKEY,
                  domain: YOURDOMAIN,
                  from: 'sender@domain.com',
                  to: 'recipient@domain.com',
                  subject: 'Some Subject'  
              }
          }
      ]

    });
```

The former will send an email for every log4js message generated. The latter will only do so if the level exceeds ERROR up to FATAL.