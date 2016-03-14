
## POST : {version}/{apiKey}/media-vault-streams/{path} 
### *Description:* 
Asynchronously uploads a new media vault resource into the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***embed*** - Optional (string). Comma separated list of resources to be contained within the current representation. 


- ***path*** - Required (string). Media vault path of the media vault resource that needs to be saved into the system. 


* * *
### *Response Codes:*


- ***201  Created*** 

 New media vault resource and its stream have been successfully saved into the system. 
Response contains result of the action. 
 ***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects contained in the response!*** 

```
 {
  "required": [
    "path"
  ],
  "properties": {
    "description": {
      "type": "string"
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
    "derivedEntries": {
      "type": "array",
      "items": {
        "$ref": "Available Object Definitions / derivedEntry"
      }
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
      "ownerUser"
    ]
  }
} 

```

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***415  Unsupported Media Type*** 

 Request is in an unsupported format. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
  -X PUT 
  -H Authorization:"bearer <token>" 
  -H Content-Type: multipart/form-data
  -F File=@[object Object]
  https://api.baasic.com/<version>/<api-key>/media-vault-streams/<media-vault-path>
  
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
      "id": {
        "type": "UID"
      },
      "mediaVaultEntryId": {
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
* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 