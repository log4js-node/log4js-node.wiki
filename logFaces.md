## UDP Appender config
```json
      {
        "type": "logFacesAppender",
        "application": "myApp",
        "remoteHost": "lfs-server.mydomain.net",
        "port": 10200
      }
```
Make sure your logFaces server has a receiver configured to listen for UDP traffic, and that it accepts json.

## HTTP Appender config
```json
      {
        "type": "logFacesAppender",
        "application": "myApp",
        "url": "http://lfs-server.mydomain.net/logs"
      }
```