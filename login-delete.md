
## DELETE : {version}/{apiKey}/login 

### *Description:* 
Asynchronously deletes previously created authentication token from the system resulting in invalidated and
            closed off login session. 


* * *
### *Parameters:*
 - ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***deleteParams*** - Required (object). Authentication token which uniquely identifies user that needs to be logged out from the system. 

```
 {
  "required": [
    "token",
    "type"
  ],
  "properties": {
    "token": {
      "type": "string"
    },
    "type": {
      "type": "string"
    }
  }
} 

```

* * *
### *Response Codes:*


- ***204  No Content*** 

 Authentication token is successfully deleted from the system, i.e user has been successfully logged out. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified authentication token does not exist in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
   -H Authorization:"forms <token>"
   -X DELETE 
   -d '{
      "token": "<token>",
      "type": "<token-type>"
   }'
   -v 
   https://api.baasic.com/<version>/<api-key>/login/
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 