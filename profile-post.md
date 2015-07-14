
## POST : {version}/{apiKey}/profiles 

### *Description:* 
Asynchronously inserts new user profile resource into the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***userProfile*** - Required (object). An user profile object that needs to be inserted into the system. 

```
 {
  "required": [],
  "properties": {
    "aboutMySelf": {
      "type": "string"
    },
    "address": {
      "type": "string"
    },
    "city": {
      "type": "string"
    },
    "country": {
      "type": "string"
    },
    "displayName": {
      "type": "string"
    },
    "dob": {
      "type": "ISO 8601 Format"
    },
    "firstName": {
      "type": "string"
    },
    "lastName": {
      "type": "string"
    },
    "mobilePhone": {
      "type": "string"
    },
    "timestamp": {
      "type": "ISO 8601 Format"
    },
    "timeZoneId": {
      "type": "string"
    },
    "webSites": {
      "type": "string"
    },
    "zipCode": {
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

* * *
### *Response Codes:*


- ***201  Created*** 

 New user profile resource has been successfully saved into the system. 
Response contains result of the action. 
```
 {
  "required": [],
  "properties": {
    "aboutMySelf": {
      "type": "string"
    },
    "address": {
      "type": "string"
    },
    "city": {
      "type": "string"
    },
    "country": {
      "type": "string"
    },
    "displayName": {
      "type": "string"
    },
    "dob": {
      "type": "ISO 8601 Format"
    },
    "firstName": {
      "type": "string"
    },
    "lastName": {
      "type": "string"
    },
    "mobilePhone": {
      "type": "string"
    },
    "timestamp": {
      "type": "ISO 8601 Format"
    },
    "timeZoneId": {
      "type": "string"
    },
    "webSites": {
      "type": "string"
    },
    "zipCode": {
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

- ***409  Conflict*** 

 Requested action could not be carried out because of a conflict in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 


* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 