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

### Status Request
*Request*  
url: `/status/{itemid}`  
method: `GET`  

*Response*  
status: `200 OK`  
content-type: `application/json`  
body:
```json
{
    "method": 803,
    "payload": 0,
    "error": ""
}
```
![](https://cloud.githubusercontent.com/assets/12039450/12517278/3f9b8b78-c132-11e5-838a-bde93e6408f9.png)

Status and error codes used in `"method"` are listed [here](https://github.com/CSCWLab2015/nxt/wiki/Status-&-Error-Codes).  
Key `"payload"` may be used to provide additional information about the status/error.