
## PUT : {version}/{apiKey}/login 

### *Description:* 
Asynchronously refreshes previously created authentication token. 


* * *
### *Parameters:*
 - ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***updateParams*** - Required (object). Authentication token that needs to be refreshed. 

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


- ***200  OK*** 

 Existing authentication token resource has been successfully refreshed. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. This response code is usually returned due to the invalid or expired authentication token. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified authentication token does not exist in the system. 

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
   -X PUT 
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