
## PUT : {version}/{apiKey}/files/{id} 
### *Description:* 
Asynchronously updates previously created file resource. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***fileEntry*** - Required (object). A file object used to update specified file resource. 
***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects referred by the current parameter!***

```
 {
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

```

- ***id*** - Required (string). File id which uniquely identifies file resource that needs to be updated. 


* * *
### *Response Codes:*


- ***204  No Content*** 

 File resource has been successfully updated in the system. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified file resource does not exist in the system. 

- ***409  Conflict*** 

 Requested action could not be carried out because of a conflict in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
  -X PUT 
  -H Content-Type: application/json
  -H Authorization:"bearer <token>" 
  -d '{
      "path":"/file-images/image.jpg", 
      "description":"description",
      "ownerUserName": "<ownerUserName>" 
   }' 
  -v
  https://api.baasic.com/<version>/<api-key>/files/<file-id>
   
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