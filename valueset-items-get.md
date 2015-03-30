
## GET : {version}/{apiKey}/value-sets/{setId}/items/{id} 

### *Description:* 
Asynchronously retrieves previously created value set item resource from the system. 


* * *
### *Parameters:*
 - ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***id*** - Required (string). Item&#39;s value or id which uniquely identifies value set item resource that needs to be retrieved. 


- ***setId*** - Required (string). Value Set&#39;s name or id which uniquely identifies value set whose item needs to be retrieved. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Value set item resource is successfully retrieved from the system. 
Response contains result of the action. 
```
 {
  "required": [
    "value"
  ],
  "properties": {
    "setId": {
      "type": "UID"
    },
    "setName": {
      "type": "string"
    },
    "value": {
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

- ***404  Not Found*** 

 Specified value set or item resource does not exist in the system. 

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
   https://api.baasic.com/<version>/<api-key>/value-sets/<set-id>/items/<value>/
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 