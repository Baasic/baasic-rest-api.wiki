
## PUT : {version}/{apiKey}/users/{username}/change-password 

### *Description:* 
Asynchronously updates user&#39;s password selection. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***recoveryParams*** - Required (object). A password recovery object used to update specified user&#39;s password selection. 

```
 {
  "required": [
    "newPassword"
  ],
  "properties": {
    "dashboardUrl": {
      "type": "string"
    },
    "newPassword": {
      "type": "string"
    },
    "sendMailNotification": {
      "type": "boolean"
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

- ***username*** - Required (string). A username which uniquely identifies an application user whose password selection needs to be updated. 


* * *
### *Response Codes:*


- ***200  OK*** 

 User&#39;s password selection has been successfully updated. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified user resource does not exist in the system. 

- ***409  Conflict*** 

 Requested action could not be carried out because of a conflict in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
   -H Authorization:"bearer <token>"
   -H Content-Type:application/json  
   -X PUT 
   -d '{
  	"sendMailNotification": "true",
  	"newPassword": "<password>"
   }'
   -v 
   https://api.baasic.com/<version>/<api-key>/users/<username>/change-password/
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 