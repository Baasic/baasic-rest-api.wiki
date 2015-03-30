
## GET : {version}/{apiKey}/article-tags/{id} 

### *Description:* 
Asynchronously retrieves previously created article tag resource. 


* * *
### *Parameters:*
 - ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***embed*** - Optional (string). Comma separated list of resources to be contained within the current representation. 


- ***id*** - Required (string). Article tag id or slug that uniquely identifies article tag resource that needs to be retrieved. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Article tag resource is successfully retrieved from the system. 
Response contains result of the action. 
```
 {
  "required": [
    "tag"
  ],
  "properties": {
    "slug": {
      "type": "string"
    },
    "sortOrder": {
      "type": "integer"
    },
    "tag": {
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

- ***204  No Content*** 

 Requested action has been successfully processed, but the response is intentionally blank. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified article tag resource does not exist in the system. 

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
   https://api.baasic.com/<version>/<api-key>/article-tags/<tag-id>/
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 