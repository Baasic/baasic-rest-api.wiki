
## PUT : {version}/{apiKey}/resources/{schemaName}/{id}/permissions 

### *Description:* 
Asynchronously creates new ACL policy for the specified dynamic resource. 


* * *
### *Parameters:*
 - ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***permissions*** - Required (array). An ACL policy object that needs to be inserted into the system. This object specifies parameters necessary
            for establishing user and/or role set of rights. 

```
 {
  "type": "array",
  "items": {
    "actionId": {
      "type": "UID"
    },
    "roleId": {
      "type": "UID"
    },
    "userId": {
      "type": "UID"
    },
    "embed": []
  }
} 

```

- ***id*** - Required (string). Id which uniquely identifies dynamic resource for which new ACL policy needs to be established. 


- ***schemaName*** - Required (string). Name of dynamic resource schema which provides unique identification of the specified dynamic resource. 


* * *
### *Response Codes:*


- ***201  Created*** 

 New ACL policy has been successfully established for the specified user and/or role. 
Response contains result of the action. 
 ***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects contained in the response!*** 
```
 {
  "type": "array",
  "items": {
    "action": {
      "type": "Available Object Definitions / ACLAction"
    },
    "role": {
      "type": "Available Object Definitions / ACLRole"
    },
    "user": {
      "type": "Available Object Definitions / ACLUser"
    },
    "actionId": {
      "type": "UID"
    },
    "roleId": {
      "type": "UID"
    },
    "userId": {
      "type": "UID"
    },
    "embed": []
  }
} 

```

- ***204  No Content*** 

 Requested action has been successfully processed, but the response is intentionally blank. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. Make sure that user and/or role parameter are specified and valid. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action because of insufficient privileges. 

- ***404  Not Found*** 

 Specified dynamic resource schema or dynamic resource does not exist in the system. 

- ***409  Conflict*** 

 Requested action could not be carried out because of a conflict in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
   -H Authorization:"forms <token>"
   -H Accept:application/json 
   -X PUT
   -d '[
  	  {
  		"actionId": "<action-id>",
  		"roleId": "<role-id>"
  	  },
  	  {
  		"actionId": "<action-id>",
  		"userId": "<user-id>"
  	  }
   ]' 
  -v 
   https://api.baasic.com/<version>/<api-key>/resources/<schema-name>/<resource-id>/permissions/
  ```   

* * *
### *Available Object Definitions:*

***ACLAction***

```
 {
    "required": [],
    "properties": {
      "id": {
        "type": "UID"
      },
      "name": {
        "type": "string"
      }
    }
 }
```
***ACLRole***

```
 {
    "required": [],
    "properties": {
      "id": {
        "type": "UID"
      },
      "name": {
        "type": "string"
      }
    }
 }
```
***ACLUser***

```
 {
    "required": [],
    "properties": {
      "id": {
        "type": "UID"
      },
      "name": {
        "type": "string"
      }
    }
 }
```
* * *



### *Notes:* 
- System supports the following ACL access actions:  
	- &quot;Create&quot;
	- &quot;Delete&quot;
	- &quot;Read&quot;
	- &quot;Update&quot;
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 