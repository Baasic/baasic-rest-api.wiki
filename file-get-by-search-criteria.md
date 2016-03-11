
## GET : {version}/{apiKey}/files 
### *Description:* 
Asynchronously retrieves file resources that match the specified criteria. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***embed*** - Optional (string). Comma separated list of resources to be contained within the current representation. 


- ***sort*** - Optional (string). A string used to set the file property to sort the result collection by. For complete list of available
            properties, see the JSON representation of file object under the Response Codes section. 


- ***rpp*** - Optional (integer). A value used to limit the size of result set per page. 


- ***page*** - Optional (integer). A value used to set the page number, i.e. to retrieve certain file subset from the storage. 


- ***searchQuery*** - Optional (string). A string value used to identify file resources using the phrase search. 


* * *
### *Response Codes:*


- ***200  OK*** 

 File subset is successfully retrieved from the system. 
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
        "$ref": "#/definitions/fileEntry"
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
    "fileEntry": {
      "required": [
        "path"
      ],
      "properties": {
        "description": {
          "type": "string"
        },
        "derivedEntries": {
          "type": "array",
          "items": {
            "$ref": "Available Object Definitions / derivedEntry"
          }
        },
        "fileExtension": {
          "type": "string"
        },
        "fileName": {
          "type": "string"
        },
        "fileSize": {
          "type": "number"
        },
        "height": {
          "type": "integer"
        },
        "metaData": {
          "type": "object"
        },
        "ownerUser": {
          "type": "Available Object Definitions / userInfo"
        },
        "ownerUserId": {
          "type": "UID"
        },
        "path": {
          "type": "string"
        },
        "policies": {
          "type": "array",
          "items": {
            "$ref": "Available Object Definitions / policy"
          }
        },
        "width": {
          "type": "integer"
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
          "derivedEntries",
          "ownerUser",
          "policies"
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

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
  -X GET 
  -H Content-Type:application/json 
  -H Authorization:"bearer <token>" 
  -v
  https://api.baasic.com/<version>/<api-key>/files/?searchQuery=<search-phrase>&page=1&rpp=10&sort=dateUpdated|asc%embed=ownerUser
  ```   

* * *
### *Available Object Definitions:*

***derivedEntry***

```
 {
    "required": [],
    "properties": {
      "fileSize": {
        "type": "number"
      },
      "height": {
        "type": "integer"
      },
      "metaData": {
        "type": "object"
      },
      "width": {
        "type": "integer"
      },
      "dateCreated": {
        "type": "ISO 8601 Format"
      },
      "dateUpdated": {
        "type": "ISO 8601 Format"
      },
      "fileEntryId": {
        "type": "UID"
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
***userInfo***

```
 {
    "required": [
      "id"
    ],
    "properties": {
      "displayName": {
        "type": "string"
      },
      "id": {
        "type": "UID"
      },
      "dateCreated": {
        "type": "ISO 8601 Format"
      },
      "dateUpdated": {
        "type": "ISO 8601 Format"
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
***policy***

```
 {
    "required": [
      "action"
    ],
    "properties": {
      "action": {
        "type": "string"
      },
      "roleId": {
        "type": "UID"
      },
      "roleName": {
        "type": "string"
      },
      "userId": {
        "type": "UID"
      },
      "userName": {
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