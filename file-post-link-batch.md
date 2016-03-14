
## POST : {version}/{apiKey}/files/batch/link 
### *Description:* 
Asynchronously inserts new file resources into the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***fileEntries*** - Required (array). A collection of file objects that need to be inserted into the system. 
***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects referred by the current parameter!***

```
 {
  "type": "array",
  "items": {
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
    "embed": []
  }
} 

```

* * *
### *Response Codes:*


- ***201  Created*** 

 New file resources have been successfully saved into the system. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Some of the specified file resources cannot be found in the system. 

- ***409  Conflict*** 

 Requested action could not be carried out because of a conflict in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
  -X POST 
  -H Content-Type: application/json 
  -H Authorization:"bearer <token>" 
  -d '[
      {
          "path":"/file-images/image.jpg", 
          "description":"description",
          "ownerUserName": "<ownerUserName>" 
       },
       {
          "path":"/file-images/image1.jpg", 
          "description":"description",
          "ownerUserName": "<ownerUserName>" 
       }
  ]' 
  -v
  https://api.baasic.com/<version>/<api-key>/baasic/files/batch/link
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
-  This action links file resources from other modules into the Files module (For example: file resources from
  the Media Vault module can be linked directly into the Files module). 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 