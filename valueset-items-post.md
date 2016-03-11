
## POST : {version}/{apiKey}/value-sets/{setId}/items 
### *Description:* 
Asynchronously inserts new value set item resource into the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***valueSetItem*** - Required (object). A value set item object that needs to be inserted into the system. 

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
    "embed": []
  }
} 

```

- ***setId*** - Required (string). Name or id of value set that needs to be updated with new item. 


* * *
### *Response Codes:*


- ***201  Created*** 

 New value set item resource has been successfully saved into the system. 
Response contains result of the action. 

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
    "embed": []
  }
} 

```

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified value set resource does not exist in the system. 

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
  	"setName": "my-set",
  	"value": "my-value-3"
   }' 
   -v 
   https://api.baasic.com/<version>/<api-key>/value-sets/<set-id>/items/
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 