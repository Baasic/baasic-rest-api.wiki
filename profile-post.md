
## POST : {version}/{apiKey}/profiles 
### *Description:* 
Asynchronously inserts new user profile resource into the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***userProfile*** - Required (object). An user profile object that needs to be inserted into the system. 
***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects referred by the current parameter!***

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
    "educations": {
      "type": "array",
      "items": {
        "$ref": "Available Object Definitions / userEducation"
      }
    },
    "firstName": {
      "type": "string"
    },
    "lastName": {
      "type": "string"
    },
    "membership": {
      "type": "Available Object Definitions / membership"
    },
    "mobilePhone": {
      "type": "string"
    },
    "skills": {
      "type": "array",
      "items": {
        "$ref": "Available Object Definitions / userSkill"
      }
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
    "work": {
      "type": "array",
      "items": {
        "$ref": "Available Object Definitions / userWork"
      }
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
    "embed": [
      "educations",
      "membership",
      "skills",
      "work"
    ]
  }
} 

```

* * *
### *Response Codes:*


- ***201  Created*** 

 New user profile resource has been successfully saved into the system. 
Response contains result of the action. 
 ***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects contained in the response!*** 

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
    "educations": {
      "type": "array",
      "items": {
        "$ref": "Available Object Definitions / userEducation"
      }
    },
    "firstName": {
      "type": "string"
    },
    "lastName": {
      "type": "string"
    },
    "membership": {
      "type": "Available Object Definitions / membership"
    },
    "mobilePhone": {
      "type": "string"
    },
    "skills": {
      "type": "array",
      "items": {
        "$ref": "Available Object Definitions / userSkill"
      }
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
    "work": {
      "type": "array",
      "items": {
        "$ref": "Available Object Definitions / userWork"
      }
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
    "embed": [
      "educations",
      "membership",
      "skills",
      "work"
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
  	"aboutMySelf": "",
      "address": "",
      "city": "",
      "country": "",
      "displayName": "<display-name>",
      "dob": null,
      "firstName": "",
      "lastName": "",
      "mobilePhone": "",
      "timestamp": null,
      "timeZoneId": "",
      "webSites": "",
      "zipCode": ""
   }' 
   -v 
   https://api.baasic.com/<version>/<api-key>/profiles/
  ```   

* * *
### *Available Object Definitions:*

***userEducation***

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
        "type": "object"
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
***membership***

```
 {
    "required": [],
    "properties": {
      "userName": {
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
***userSkill***

```
 {
    "required": [],
    "properties": {
      "skill": {
        "type": "object"
      },
      "skillId": {
        "type": "UID"
      },
      "skillName": {
        "type": "string"
      },
      "userId": {
        "type": "UID"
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
***userWork***

```
 {
    "required": [],
    "properties": {
      "company": {
        "type": "object"
      },
      "companyId": {
        "type": "UID"
      },
      "companyName": {
        "type": "string"
      },
      "endDate": {
        "type": "ISO 8601 Format"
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