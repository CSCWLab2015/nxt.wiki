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
![](https://cloud.githubusercontent.com/assets/12039450/12516357/58b059c2-c12d-11e5-8233-8ad077559ccb.png)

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
![](https://cloud.githubusercontent.com/assets/12039450/12671973/679904ca-c673-11e5-97c5-cea1da8cc194.png)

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

![](https://cloud.githubusercontent.com/assets/12039450/12672085/089b265a-c674-11e5-8ef5-9155693bc04f.png)
Status and error codes used in `"method"` are listed [here](https://github.com/CSCWLab2015/nxt/wiki/Status-&-Error-Codes).  
Key `"payload"` may be used to provide additional information about the status/error.