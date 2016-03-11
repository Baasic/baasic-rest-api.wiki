
## POST : {version}/{apiKey}/permissions 
### *Description:* 
Asynchronously inserts new access policy into the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***policy*** - Required (object). An access policy object that needs to be inserted into the system. This object specifies parameters
            necessary for establishing user and/or role set of rights. 
***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects referred by the current parameter!***

```
 {
  "required": [],
  "properties": {
    "actions": {
      "type": "array",
      "items": {
        "$ref": "Available Object Definitions / accessAction"
      }
    },
    "name": {
      "type": "string"
    },
    "role": {
      "type": "string"
    },
    "section": {
      "type": "string"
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
    "embed": [
      "actions"
    ]
  }
} 

```

* * *
### *Response Codes:*


- ***201  Created*** 

 New access policy has been successfully established for the specified user and/or role. 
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
        "$ref": "#/definitions/accessPolicy"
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
    "accessPolicy": {
      "required": [],
      "properties": {
        "actions": {
          "type": "array",
          "items": {
            "$ref": "Available Object Definitions / accessAction"
          }
        },
        "name": {
          "type": "string"
        },
        "role": {
          "type": "string"
        },
        "section": {
          "type": "string"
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
        "embed": [
          "actions"
        ]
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

 System refuses to fulfill the requested action because of insufficient privileges. 

- ***409  Conflict*** 

 Requested action could not be carried out because of a conflict in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
   -H Authorization:"bearer <token>"
   -H Accept:application/json 
   -X POST
   -d '{
  	"actions": [
  		{
  			"id":"<action-id>",
  			"abrv": "Create"
  		},
  		{
  			"id":"<action-id>",
  			"abrv": "Update"
  		}
  	],
  	"section": "<section-name>",
  	"role": "<role-name>",
  	"userName": "<username>"
   }' 
  -v 
   https://api.baasic.com/<version>/<api-key>/permissions/
  ```   

* * *
### *Available Object Definitions:*

***accessAction***

```
 {
    "required": [],
    "properties": {
      "abrv": {
        "type": "string"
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
-  To manage ACL permissions “Full” access action should be granted. "Full" access action overrides the
  object-level ACL permissions granting you unrestricted access to end-point and object-level resources. 
- Access sections supported by the system:  
	- &quot;ApplicationSettings&quot;
	- &quot;ArticleArchiveModule&quot;
	- &quot;ArticleCommentModule&quot;
	- &quot;ArticleModule&quot;
	- &quot;ArticleRatingModule&quot;
	- &quot;ArticleSubscriptionModule&quot;
	- &quot;Files&quot;
	- &quot;KeyValueStore&quot;
	- &quot;ResourceSchema&quot;
	- &quot;Roles&quot;
	- &quot;Users&quot;
	- &quot;ValueSetStore&quot;
- Default roles which are established upon application creation:  
	- &quot;Administrators&quot;
	- &quot;Anonymous&quot;
	- &quot;Users&quot;
- Access actions supported by the system:  
	- &quot;Create&quot;
	- &quot;Delete&quot;
	- &quot;Full&quot;
	- &quot;Read&quot;
	- &quot;Update&quot;
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 