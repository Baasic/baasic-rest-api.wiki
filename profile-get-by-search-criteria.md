
## GET : {version}/{apiKey}/profiles 
### *Description:* 
Asynchronously retrieves user profile resources that match the specified criteria. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***embed*** - Optional (string). Comma separated list of resources to be contained within the current representation. 


- ***sort*** - Optional (string). A string used to set the user profile property to sort the result collection by. For complete list of
            available properties, see the JSON representation of user profile object under the Response Codes section. 


- ***rpp*** - Optional (integer). A value used to limit the size of result set per page. 


- ***page*** - Optional (integer). A value used to set the page number, i.e. to retrieve certain user profile subset from the storage. 


- ***searchQuery*** - Optional (string). A string referencing user profile properties using the phrase or BQL (Baasic Query Language) search. 


* * *
### *Response Codes:*


- ***200  OK*** 

 User profile subset is successfully retrieved from the system. 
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
        "$ref": "#/definitions/userProfile"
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
    "userProfile": {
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
   https://api.baasic.com/<version>/<api-key>/profiles/?searchQuery=<search-phrase>&page=1&rpp=10&sort=displayName|desc&embed=educations,skills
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