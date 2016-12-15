### Options
* `url` - URL to post log messages to when using HTTP receiver
or
* `remoteHost` - IP or hostname to send logs to when using UDP receiver
* `port` - port on remoteHost to send logs to when using UDP receiver

### UDP Appender config
```json
      {
        "type": "logFacesAppender",
        "application": "myApp",
        "remoteHost": "lfs-server.mydomain.net",
        "port": 55201
      }
```
Make sure your logFaces server has a receiver configured to listen for UDP traffic, and that it accepts json.  
This is how UDP receivers should look in logFaces server admin, note the protocol, port number and format.   
 
![UDP receiver](http://www.moonlit-software.com/logfaces/web/images/external/udp-rx.png)

### HTTP Appender config
```json
      {
        "type": "logFacesAppender",
        "application": "myApp",
        "url": "http://lfs-server.mydomain.net/logs"
      }
```

This is how WEB receivers should look in logFaces server admin, note servlet mapping url part and format.   

![UDP receiver](http://www.moonlit-software.com/logfaces/web/images/external/servlet-rx.png)
