
## POST : {version}/{apiKey}/schemas 
### *Description:* 
Asynchronously inserts new dynamic resource schema into the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***schema*** - Required (object). A dynamic resource schema object that needs to be inserted into the system. 
***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects referred by the current parameter!***

```
 {
  "required": [
    "name",
    "schema"
  ],
  "properties": {
    "description": {
      "type": "string"
    },
    "enforceSchemaValidation": {
      "type": "boolean"
    },
    "name": {
      "type": "string"
    },
    "owner": {
      "type": "Available Object Definitions / owner"
    },
    "ownerId": {
      "type": "UID"
    },
    "schema": {
      "type": "object",
      "description": "A JSON object which is used as declarative format for describing the structure of intended JSON data and for validating data against it."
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
      "owner"
    ]
  }
} 

```

* * *
### *Response Codes:*


- ***200  OK*** 

 New dynamic resource schema has been successfully saved into the system. 
Response contains result of the action. 
 ***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects contained in the response!*** 

```
 {
  "required": [
    "name",
    "schema"
  ],
  "properties": {
    "description": {
      "type": "string"
    },
    "enforceSchemaValidation": {
      "type": "boolean"
    },
    "name": {
      "type": "string"
    },
    "owner": {
      "type": "Available Object Definitions / owner"
    },
    "ownerId": {
      "type": "UID"
    },
    "schema": {
      "type": "object",
      "description": "A JSON object which is used as declarative format for describing the structure of intended JSON data and for validating data against it."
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
      "owner"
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
   -H Content-Type:application/json  
   -X POST 
   -d '{
  	"schema": {
  		"type": "object",
  		"properties": {
  			"id": {
  				"title": "Unique Identifier",
  				"readonly": true,
  				"hidden": true,
  				"type": "string"
  			},
  			"description": {
  				"type": "string"
  			}
  		}
  	},
  	"name": "<schema-name>",
  	"description": "<schema-description>",
  	"enforceSchemaValidation": true
   }' 
   -v 
   https://api.baasic.com/<version>/<api-key>/schemas/
  ```   


***JSON***
  
 ```
  {
    "description": "Dynamic Resource Schema Description",
    "enforceSchemaValidation": false,
    "name": "DynamicResourceSchema",
    "ownerId": "av3g5IZCMqoIPwGq0DFv93",
    "schema": {
      "type": "object",
      "properties": {
        "id": {
          "title": "Unique Identifier",
          "readonly": true,
          "hidden": true,
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "total": {
          "type": "integer"
        },
        "tags": {
          "type": "array",
          "items": {
            "type": "string",
            "properties": {
              
            }
          }
        }
      }
    },
    "dateCreated": "2015-01-01T10:15:00.567Z",
    "dateUpdated": "2015-01-01T10:15:00.567Z",
    "id": "PCTNOAmKaacwAgHX0FQBD2",
    "_embedded": {
      "owner": {  
      }
    }
 }
  ```   

* * *
### *Available Object Definitions:*

***owner***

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