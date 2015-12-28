
## GET : {version}/{apiKey}/articles/{articleId}/comments/{commentId}/replies 
### *Description:* 
Asynchronously retrieves article comment reply resources by specified search criteria. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***embed*** - Optional (string). Comma separated list of resources to be contained within the current representation. 


- ***sort*** - Optional (string). A string used to set the article comment reply property to sort the result collection by. For complete list
            of available properties, see the JSON representation of article comment object under the Response Codes section. 


- ***rpp*** - Optional (integer). A value used to limit the size of result set per page. 


- ***page*** - Optional (integer). A value used to set the page number, i.e. to retrieve certain article comment reply subset from the storage. 


- ***statuses*** - Optional (string). Comma separated list of article comment reply states that specify where search should be done.  Supported values are:  
	- &quot;Spam&quot; = 2
	- &quot;Reported&quot; = 4
	- &quot;Flagged&quot; = 8
	- &quot;UnApproved&quot; = 16



- ***searchQuery*** - Optional (string). A string referencing article comment reply properties using the phrase or BQL (Baasic Query Language) search. 


- ***commentId*** - Required (UID). Comment id which uniquely identifies comment whose reply resources need to be retrieved. 


- ***articleId*** - Required (string). Article id which uniquely identifies article whose comment reply resources need to be retrieved. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Article comment  reply resource subset is successfully retrieved from the system. 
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
        "$ref": "#/definitions/articleComment"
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
    "articleComment": {
      "required": [],
      "properties": {
        "approveDate": {
          "type": "ISO 8601 Format"
        },
        "article": {
          "type": "Available Object Definitions / article"
        },
        "articleId": {
          "type": "UID"
        },
        "author": {
          "type": "string"
        },
        "comment": {
          "type": "string"
        },
        "email": {
          "type": "string"
        },
        "flagDate": {
          "type": "ISO 8601 Format"
        },
        "isApproved": {
          "type": "boolean"
        },
        "isFlagged": {
          "type": "boolean"
        },
        "isReported": {
          "type": "boolean"
        },
        "isSpam": {
          "type": "boolean"
        },
        "replies": {
          "type": "array",
          "items": {
            "$ref": "Available Object Definitions / articleCommentEmbedCommentReply"
          }
        },
        "reportDate": {
          "type": "ISO 8601 Format"
        },
        "spamDate": {
          "type": "ISO 8601 Format"
        },
        "user": {
          "type": "Available Object Definitions / author"
        },
        "userId": {
          "type": "UID"
        },
        "website": {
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
          "article",
          "replies",
          "user"
        ]
      }
    }
  }
} 

```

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
   https://api.baasic.com/<version>/<api-key>/articles/<article-id>/comments/<comment-id>/replies?searchQuery=<search-phrase>&statuses=approved&page=1&rpp=10&sort=dateUpdated|desc&embed=User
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
***articleCommentEmbedCommentReply***

```
 {
    "required": [],
    "properties": {
      "approveDate": {
        "type": "ISO 8601 Format"
      },
      "author": {
        "type": "string"
      },
      "commentId": {
        "type": "UID"
      },
      "email": {
        "type": "string"
      },
      "flagDate": {
        "type": "ISO 8601 Format"
      },
      "isApproved": {
        "type": "boolean"
      },
      "isFlagged": {
        "type": "boolean"
      },
      "isReported": {
        "type": "boolean"
      },
      "isSpam": {
        "type": "boolean"
      },
      "reply": {
        "type": "string"
      },
      "reportDate": {
        "type": "ISO 8601 Format"
      },
      "spamDate": {
        "type": "ISO 8601 Format"
      },
      "user": {
        "type": "object"
      },
      "userId": {
        "type": "UID"
      },
      "website": {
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