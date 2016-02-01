Sends logging events using e-mail through mailgun API.

### Dependencies
The appender relies on ["mailgun-js"](https://github.com/1lobby/mailgun-js) to send the emails. Note that it is not included on the log4js package.json, so if you intend to use this appender you should install it.

`npm install mailgun-js`

### Configuration

recipient - email recipients, (by the moment only accepts one recipient)  
sender - sender email  
subject - subject of email message  
apiKey - Mailgun Private API Key  
domain - You sending domain (eg: yourdomain.com)