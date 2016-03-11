
## PUT : {version}/{apiKey}/profiles/{userId}/educations/{id} 
### *Description:* 
Asynchronously updates previously created user education resource. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***userEducation*** - Required (object). An user education object used to update specified user education resource. 
***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects referred by the current parameter!***

```
 {
  "required": [],
  "properties": {
    "degree": {
      "type": "string"
    },
    "endDate": {
      "type": "ISO 8601 Format"
    },
    "grade": {
      "type": "string"
    },
    "organization": {
      "type": "Available Object Definitions / organization"
    },
    "organizationId": {
      "type": "UID"
    },
    "organizationName": {
      "type": "string"
    },
    "startDate": {
      "type": "ISO 8601 Format"
    },
    "summary": {
      "type": "string"
    },
    "userId": {
      "type": "UID"
    },
    "userProfile": {
      "type": "Available Object Definitions / userProfile"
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
      "organization",
      "userProfile"
    ]
  }
} 

```

- ***id*** - Required (UID). User education id which uniquely identifies user education resource that needs to be updated. 


- ***userId*** - Required (string). User profile id or display name which uniquely identifies user profile whose education resource needs to be updated. 


* * *
### *Response Codes:*


- ***204  No Content*** 

 Requested action has been successfully processed, but the response is intentionally blank. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified user education resource does not exist in the system. 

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
   -X PUT 
   -d '{
    "degree": "<degree>",
    "endDate": "2015-07-20T08:45:01.933624",
    "grade": "",
    "organizationId": null,
    "organizationName": "<organization-name>",
    "startDate": "2015-05-28T08:45:01.933624",
    "summary": "<summary>"
   }' 
   -v 
   https://api.baasic.com/<version>/<api-key>/profiles/<profile-id>/educations/<education-id>/
  ```   

* * *
### *Available Object Definitions:*

***organization***

```
 {
    "required": [],
    "properties": {
      "description": {
        "type": "string"
      },
      "name": {
        "type": "string"
      },
      "slug": {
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
***userProfile***

```
 {
    "required": [],
    "properties": {
      "displayName": {
        "type": "string"
      },
      "firstName": {
        "type": "string"
      },
      "lastName": {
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