
## GET : {version}/{apiKey}/permissions/sections/{sectionAbrv} 
### *Description:* 
Asynchronously retrieves access policy resources that match the specified search criteria. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***embed*** - Optional (string). Comma separated list of resources to be contained within the current representation. 


- ***sort*** - Optional (string). A string used to set the access policy property to sort the result collection by. For complete list of
            available properties, see the JSON representation of access policy object under the Response Codes section. 


- ***searchQuery*** - Optional (string). A string value used to identify access policy resources using the phrase search. 


- ***sectionAbrv*** - Required (string). Section abbreviation which identifies part of the application for which security privileges can be retrieved
            and managed. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Access policy resource subset is successfully retrieved from the system. 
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
        "$ref": "#/definitions/accessPolicy"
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
    "accessPolicy": {
      "required": [],
      "properties": {
        "actions": {
          "type": "array",
          "items": {
            "$ref": "Available Object Definitions / accessAction"
          }
        },
        "name": {
          "type": "string"
        },
        "role": {
          "type": "string"
        },
        "section": {
          "type": "string"
        },
        "userName": {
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
          "actions"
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
   -H Authorization:"bearer <token>"
   -H Accept:application/json 
   -X GET 
   -v 
   https://api.baasic.com/<version>/<api-key>/permissions/sections/<section-name>/?searchQuery=<search-phrase>&sort=name|asc&embed=user
  ```   

* * *
### *Available Object Definitions:*

***accessAction***

```
 {
    "required": [],
    "properties": {
      "abrv": {
        "type": "string"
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
-  To manage ACL permissions “Full” access action should be granted. "Full" access action overrides the
  object-level ACL permissions granting you unrestricted access to end-point and object-level resources. 
- Access sections supported by the system:  
	- &quot;ApplicationSettings&quot;
	- &quot;ArticleArchiveModule&quot;
	- &quot;ArticleCommentModule&quot;
	- &quot;ArticleModule&quot;
	- &quot;ArticleRatingModule&quot;
	- &quot;ArticleSubscriptionModule&quot;
	- &quot;Files&quot;
	- &quot;KeyValueStore&quot;
	- &quot;ResourceSchema&quot;
	- &quot;Roles&quot;
	- &quot;Users&quot;
	- &quot;ValueSetStore&quot;
- System supports the following access actions:  
	- &quot;Create&quot;
	- &quot;Delete&quot;
	- &quot;Full&quot;
	- &quot;Read&quot;
	- &quot;Update&quot;
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 