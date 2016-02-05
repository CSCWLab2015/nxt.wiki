### Job Submission
*Request*  
url: `/job`  
method: `POST`  
content-type: `application/json`  
body:
```json
{
	"type": "print",
	"letter": "A"
}
```

*Success Response*  
status: `202 Accepted`  

*Error Response*  
status: `400 Bad Request`  
content-type: `application/json`  
body:
```json
{
    "error": "error message"
}
```
![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/jiayan%201.png?raw=true)

### Command
*Request*  
url: `/command/{command_name}`  
method: `POST`  

*Success Response*  
status: `202 Accepted`  

*Error Response*  
status: `400 Bad Request`  
content-type: `application/json`  
body:
```json
{
    "error": "error message"
}
```

*Supported commands are:* `start`, `stop`
![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/jiayan2.png?raw=true)

### Status Updates
Status updated are submitted to WebServer's [configured](https://github.com/CSCWLab2015/nxt/blob/master/router/config.json) status endpoint with the following specification:  
method: `POST`  
content-type: `application/json`  
body:
```json
{
	"time": "timestamp_in_nanoseconds",
	"method": "status_or_error_codes",
	"payload": "optional_payload"
}
```

![](https://github.com/CSCWLab2015/nxt/blob/master/wiki/images/jiayan3.png?raw=true)
Status and error codes used in `"method"` are listed [here](https://github.com/CSCWLab2015/nxt/wiki/Status-&-Error-Codes).  
Key `"payload"` may be used to provide additional information about the status/error.