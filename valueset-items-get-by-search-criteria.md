
## GET : {apiKey}/value-sets/{setId}/items 




* * *
### *Parameters:*


- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***embed*** - Optional (string).  


- ***sort*** - Optional (string).  


- ***rpp*** - Optional (integer).  


- ***page*** - Optional (integer).  


- ***searchQuery*** - Optional (string).  


- ***setId*** - Required (string).  


* * *
### *Response Codes:*


- ***200  OK*** 

 Value set item subset is successfully retrieved from the system. 
Response contains result of the action. 
```
 {
  "required": [],
  "properties": {
    "embed": {
      "type": "string"
    },
    "item": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/valueSetItem"
      }
    },
    "page": {
      "type": "integer"
    },
    "recordsPerPage": {
      "type": "integer"
    },
    "searchQuery": {
      "type": "string"
    },
    "sort": {
      "type": "string"
    },
    "totalRecords": {
      "type": "integer"
    }
  },
  "definitions": {
    "valueSetItem": {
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

 Specified value set item subset does not exist in the system. 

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
   https://api.baasic.com/v1/<api-key>/value-sets/<set-id>/items/?searchQuery=<search-phrase>&page=1&rpp=10&sort=Value|asc
  ```   

* * *
### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 

