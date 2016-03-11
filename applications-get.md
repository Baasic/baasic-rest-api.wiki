
## GET : {version}/{apiKey}/applications 
### *Description:* 
Asynchronously retrieves application settings of the specified application. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Application resource is successfully retrieved from the system. 
Response contains result of the action. 
 ***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects contained in the response!*** 

```
 {
  "required": [
    "applicationTitle"
  ],
  "properties": {
    "allowAnyOrigin": {
      "type": "boolean"
    },
    "allowUserRegistration": {
      "type": "boolean"
    },
    "applicationTitle": {
      "type": "string"
    },
    "captchaPrivateKey": {
      "type": "string"
    },
    "identifier": {
      "type": "string"
    },
    "isActive": {
      "type": "boolean"
    },
    "mailFromAddress": {
      "type": "string"
    },
    "origins": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "role": {
      "type": "array",
      "items": {
        "$ref": "Available Object Definitions / role"
      }
    },
    "snProvider": null,
    "dateCreated": {
      "type": "ISO 8601 Format"
    },
    "dateUpdated": {
      "type": "ISO 8601 Format"
    },
    "id": {
      "type": "UID"
    },
    "SNProvider": {
      "type": "array",
      "items": {
        "$ref": "Available Object Definitions / SNProvider"
      }
    },
    "embed": [
      "role",
      "SNProvider"
    ]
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

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified application resource does not exist in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
   -H Authorization:"bearer <token>"
   -H Accept:application/json 
   -X GET 
   -v 
   https://api.baasic.com/<version>/<api-key>/applications/
  ```   

* * *
### *Available Object Definitions:*

***role***

```
 {
    "required": [],
    "properties": {
      "abrv": {
        "type": "string"
      },
      "id": {
        "type": "UID"
      }
    }
 }
```
***SNProvider***

```
 {
    "required": [],
    "properties": {
      "id": {
        "type": "UID"
      },
      "key": {
        "type": "string"
      },
      "secret": {
        "type": "string"
      }
    }
 }
```
* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 