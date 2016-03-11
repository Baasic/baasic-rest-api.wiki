
## GET : {version}/{apiKey}/media-vault-preprocessing-settings/{id} 
### *Description:* 
Asynchronously retrieves media vault preprocessing provider settings from the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***id*** - Required (string). Preprocessing provider id which uniquely identifies preprocessing provider whose settings need to be retrieved. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Requested media vault preprocessing provider settings are successfully retrieved from the system. 
Response contains result of the action. 

```
 {
  "required": [
    "abrv",
    "name"
  ],
  "properties": {
    "abrv": {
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

- ***404  Not Found*** 

 Specified media vault preprocessing provider does not exist in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
  -X GET 
  -H Content-Type: application/json 
  -H Authorization:"bearer <token>"   
  -v
  https://api.baasic.com/<version>/<api-key>/media-vault-preprocessing-settings/<preprocessing-settings-id>
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 