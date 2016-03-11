
## GET : {version}/{apiKey}/articles/{articleId}/ratings/{id} 
### *Description:* 
Asynchronously retrieves previously created article rating resource by specified article and rating identifiers. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***embed*** - Optional (string). Comma separated list of resources to be contained within the current representation. 


- ***id*** - Required (UID). Id which uniquely identifies article rating resource that needs to be retrieved. 


- ***articleId*** - Required (string). Article slug or id which uniquely identifies article whose rating resource needs to be retrieved. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Article rating resource is successfully retrieved from the system. 
Response contains result of the action. 
 ***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects contained in the response!*** 

```
 {
  "required": [
    "articleId",
    "rating",
    "userId"
  ],
  "properties": {
    "article": {
      "type": "Available Object Definitions / article"
    },
    "articleId": {
      "type": "UID"
    },
    "ratedOn": {
      "type": "ISO 8601 Format"
    },
    "rating": {
      "type": "integer"
    },
    "user": {
      "type": "Available Object Definitions / author"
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
    "embed": [
      "article",
      "user"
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

 Specified article rating resource does not exist in the system. 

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
   https://api.baasic.com/<version>/<api-key>/articles/<article-id>/ratings/<rating-id>/
  ```   

* * *
### *Available Object Definitions:*

***article***

```
 {
    "required": [],
    "properties": {
      "allowComments": {
        "type": "boolean"
      },
      "archiveDate": {
        "type": "ISO 8601 Format"
      },
      "author": {
        "type": "object"
      },
      "authorId": {
        "type": "UID"
      },
      "comments": {
        "type": "array",
        "items": {
          "type": "object"
        }
      },
      "content": {
        "type": "string"
      },
      "publishDate": {
        "type": "ISO 8601 Format"
      },
      "ratings": {
        "type": "array",
        "items": {
          "type": "object"
        }
      },
      "slug": {
        "type": "string"
      },
      "status": {
        "type": "integer"
      },
      "tags": {
        "type": "array",
        "items": {
          "type": "object"
        }
      },
      "title": {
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
***author***

```
 {
    "required": [
      "id"
    ],
    "properties": {
      "displayName": {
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
* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 