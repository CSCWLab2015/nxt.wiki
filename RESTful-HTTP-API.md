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