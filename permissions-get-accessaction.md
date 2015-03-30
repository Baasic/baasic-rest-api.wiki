
## GET : {version}/{apiKey}/permissions/actions/{id} 

### *Description:* 
Asynchronously retrieves access action resource from the system. 


* * *
### *Parameters:*
 - ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***id*** - Required (string). An access action abbreviation which uniquely identifies access action resource that needs to be retrieved.  Supported values are:  
	- &quot;Create&quot;
	- &quot;Delete&quot;
	- &quot;Full&quot;
	- &quot;Read&quot;
	- &quot;Update&quot;



* * *
### *Response Codes:*


- ***200  OK*** 

 Access action resource is successfully retrieved from the system. 
Response contains result of the action. 
```
 {
  "required": [],
  "properties": {
    "abrv": {
      "type": "string"
    },
    "description": {
      "type": "string"
    },
    "name": {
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

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
   -H Accept:application/json 
   -X GET
   -v 
   https://api.baasic.com/<version>/<api-key>/permissions/actions/<action-id>/
  ```   

* * *



### *Notes:* 
-  To manage ACL permissions “Full” access action should be granted. "Full" access action overrides the
  object-level ACL permissions granting you unrestricted access to end-point and object-level resources. 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 