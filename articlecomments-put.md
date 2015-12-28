
## PUT : {version}/{apiKey}/articles/{articleId}/comments/{id} 
### *Description:* 
Asynchronously updates previously created article comment resource. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***articleComment*** - Required (object). An article object used to update specified article comment resource. 
***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects referred by the current parameter!***

```
 {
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

```

- ***id*** - Required (UID). Id which identifies article comment resource that needs to be updated. 


- ***articleId*** - Required (string). Article slug or id which uniquely identifies article whose comment resource needs to be updated. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Existing article comment resource has been successfully updated. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified article or article comment resource does not exist in the system. 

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
      "author": "<author>",
      "comment": "<comment>",
      "email": "<email>"
   }' 
   -v 
   https://api.baasic.com/<version>/<api-key>/articles/<article-id>/comments/<comment-id>/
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