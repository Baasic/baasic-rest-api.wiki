
## PUT : {version}/{apiKey}/article-tags/{id} 

### *Description:* 
Asynchronously updates previously created article tag resource. 


* * *
### *Parameters:*
 - ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***tag*** - Required (object). An article tag object used to update specified article tag resource. 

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

- ***id*** - Required (string). Article tag id or slug that uniquely identifies article tag resource that needs to be updated. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Existing article tag resource has been successfully updated. 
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

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified article tag resource does not exist in the system. 

- ***409  Conflict*** 

 Requested action could not be carried out because of a conflict in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
   -H Authorization:"forms <token>"
   -H Content-Type:application/json  
   -X PUT 
   -d '{
  	"tag": "my-new-tag",	
      "slug": "my-new-tag"
   }' 
   -v 
   https://api.baasic.com/<version>/<api-key>/article-tags/<tag-id>/
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 