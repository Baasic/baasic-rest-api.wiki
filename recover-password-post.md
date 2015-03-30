
## POST : {version}/{apiKey}/recover-password 

### *Description:* 
Asynchronously initiates a password recovery process for the specified user. 


* * *
### *Parameters:*
 - ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***passwordRecoveryParams*** - Required (object). A password recovery object which contains parameters required for the password retrieval request. 

```
 {
  "required": [
    "recoverUrl",
    "userName"
  ],
  "properties": {
    "challengeIdentifier": {
      "type": "string"
    },
    "challengeResponse": {
      "type": "string"
    },
    "recoverUrl": {
      "type": "string"
    },
    "userName": {
      "type": "string"
    },
    "dateCreated": {
      "type": "ISO 8601 Format"
    },
    "dateUpdated": {
      "type": "ISO 8601 Format"
    },
    "id": {
      "type": "UID"
    },
    "embed": []
  }
} 

```

* * *
### *Response Codes:*


- ***201  Created*** 

 A password recovery process has been successfully initiated. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified user does not exist in the system. 

- ***409  Conflict*** 

 Requested action could not be carried out because of a conflict in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
   -H Content-Type:application/json  
   -X POST 
   -d '{
  	"challengeIdentifier": "<challenge-identifier>",
  	"challengeResponse":"<challenge-response>",
  	"recoverUrl": "<web-site-url>",
  	"username": "<username>"
   }'
   -v 
   https://api.baasic.com/<version>/<api-key>/recover-password/
  ```   

* * *



### *Notes:* 
-  If request succeeds, a password retrieval request will be initiated which will send a confirmation link to
  the email address associated with the specified user. 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 