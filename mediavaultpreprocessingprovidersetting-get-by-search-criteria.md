
## GET : {version}/{apiKey}/media-vault-preprocessing-settings 
### *Description:* 
Asynchronously retrieves media vault preprocessing provider settings that match the specified criteria. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***sort*** - Optional (string). A string used to set the media vault preprocessing provider settings property to sort the result collection
            by. For complete list of available properties, see the JSON representation of file object under the Response
            Codes section. 


- ***rpp*** - Optional (integer). A value used to limit the size of result set per page. 


- ***page*** - Optional (integer). A value used to set the page number, i.e. to retrieve certain media vault preprocessing provider settings
            subset from the storage. 


- ***searchQuery*** - Optional (string). A string value used to identify media vault preprocessing provider settings using the phrase search. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Media vault preprocessing provider settings subset is successfully retrieved from the system. 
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
        "$ref": "#/definitions/mediaVaultPreprocessingProviderSetting"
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
    "mediaVaultPreprocessingProviderSetting": {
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
  https://api.baasic.com/<version>/<api-key>/media-vault-preprocessing-settings/?searchQuery=<search-phrase>page=1&rpp=10&sort=dateUpdated|desc
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 