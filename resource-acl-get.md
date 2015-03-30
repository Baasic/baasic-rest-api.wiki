
## GET : {version}/{apiKey}/resources/{schemaName}/{id}/permissions 

### *Description:* 
Asynchronously retrieves collection of object-level ACL policies established for the specified dynamic resource. 


* * *
### *Parameters:*
 - ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***id*** - Required (string). Id which uniquely identifies dynamic resource whose ACL permissions need to be retrieved. 


- ***schemaName*** - Required (string). Name of dynamic resource schema which provides unique identification of the specified dynamic resource. 


* * *
### *Response Codes:*


- ***200  OK*** 

 ACL policies are successfully retrieved from the system. 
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

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action because of insufficient privileges. 

- ***404  Not Found*** 

 Specified dynamic resource schema or dynamic resource does not exist in the system. 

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