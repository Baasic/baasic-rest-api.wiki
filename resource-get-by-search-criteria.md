
## GET : {version}/{apiKey}/resources/{schemaName} 

### *Description:* 
Asynchronously retrieves previously created dynamic resources from the system. 


* * *
### *Parameters:*
 - ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***embed*** - Optional (string). Comma separated list of resources to be contained within the current representation. 


- ***sort*** - Optional (string). A string used to set the dynamic resource property to sort the result collection by. For complete list of
            available properties, see the JSON representation of dynamic resource object under the Available Object
            Definitions section. 


- ***rpp*** - Optional (integer). A value used to limit the size of result set per page. 


- ***page*** - Optional (integer). A value used to set the page number, i.e. to retrieve certain dynamic resource subset from the storage. 


- ***searchQuery*** - Optional (string). A string referencing dynamic resource properties using the phrase or BQL (Baasic Query Language) search. 


- ***schemaName*** - Required (string). Name of dynamic resource schema whose dynamic resources need to be retrieved. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Dynamic resources are successfully retrieved from the system. 
Response contains result of the action. 
 ***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects contained in the response!*** 
```
 {
  "required": [],
  "properties": {
    "embed": [
      "item"
    ],
    "item": {
      "type": "array",
      "items": {
        "$ref": "Available Object Definitions / dynamicObject"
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

 Specified dynamic resource schema does not exist in the system. 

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
   https://api.baasic.com/<version>/<api-key>/resources/<schema-name>/?searchQuery=<search-phrase>&page=1&rpp=10&sort=Id|asc&embed=owner
  ```   

* * *
### *Available Object Definitions:*

***dynamicObject***

```
 {
    "required": [],
    "properties": {
      "embed": {
        "type": "array",
        "items": {
          "type": "string"
        }
      },
      "id": {
        "type": "string"
      }
    }
 }
```
* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 