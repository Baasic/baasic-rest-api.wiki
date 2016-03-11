
## POST : {version}/{apiKey}/value-sets 
### *Description:* 
Asynchronously inserts new value set resource into the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***valueSet*** - Required (object). A value set object that needs to be inserted into the system. 
***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects referred by the current parameter!***

```
 {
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

```

* * *
### *Response Codes:*


- ***201  Created*** 

 New value set resource has been successfully saved into the system. 
Response contains result of the action. 
 ***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects contained in the response!*** 

```
 {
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
  	"name": "my-set",
  	"description": "My Value Set",
  	"values": [
  		{
  			"Value": "my-value-1"
  		},
  		{
  			"Value": "my-value-2"
  		}
  	]
   }' 
   -v 
   https://api.baasic.com/<version>/<api-key>/value-sets/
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