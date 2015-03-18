
## GET : {apiKey}/value-sets 

### *Description:* 
Asynchronously retrieves value set resources that match the specified criteria. 



* * *
### *Parameters:*


- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***embed*** - Optional (string). Comma separated list of resources to be contained within the current representation. 


- ***sort*** - Optional (string). A string used to set the value set property to sort the result collection by. For complete list of available
            properties, see the JSON representation of value set object under the Response Codes section. 


- ***rpp*** - Optional (integer). A value used to limit the size of result set per page. 


- ***page*** - Optional (integer). A value used to set the page size, i.e. to retrieve certain value set subset from the storage. 


- ***searchQuery*** - Optional (string). A string value used to identify value set resources in the system. Only value set whose property matches the
            search keyword will be listed. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Value set resource subset is successfully retrieved from the system. 
Response contains result of the action. 
 ***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects contained in the response!*** 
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
        "$ref": "#/definitions/valueSet"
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
    "valueSet": {
      "required": [
        "name"
      ],
      "properties": {
        "values": {
          "type": "array",
          "items": {
            "$ref": "Available Object Definitions / valueSetItem"
          }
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
        "embed": [
          "values"
        ]
      }
    }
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

 Specified value set resource subset does not exist in the system. 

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
   https://api.baasic.com/v1/<api-key>/value-sets/?searchQuery=<search-phrase>&page=1&rpp=10&sort=Name|asc&embed=Values
  ```   

* * *
### *Available Object Definitions:*

***valueSetItem***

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
      "embed": {
        "type": "array",
        "items": {
          "type": "string"
        }
      }
    }
 }
```
* * *
### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 

-  *** Search Details***
  
  - See the JSON representation of value set object under the Response Codes section for complete list of
    value set properties. Note that some properties may not be searchable.
  - Search is case-insensitive. 
