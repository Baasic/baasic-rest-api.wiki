
## POST : {version}/{apiKey}/articles/{articleId}/comments/{commentId}/replies 
### *Description:* 
Asynchronously inserts new article comment reply resource into the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***articleComment*** - Required (object). An article comment reply object that needs to be inserted into the system. 
***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects referred by the current parameter!***

```
 {
  "required": [],
  "properties": {
    "options": {
      "type": "Available Object Definitions / commentOptions"
    },
    "approveDate": {
      "type": "ISO 8601 Format"
    },
    "author": {
      "type": "string"
    },
    "comment": {
      "type": "Available Object Definitions / articleCommentReplyEmbedComment"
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
      "options",
      "comment",
      "user"
    ]
  }
} 

```

- ***commentId*** - Required (UID). Comment id which uniquely identifies comment that needs to be updated with new reply resource. 


- ***articleId*** - Required (string). Article id which uniquely identifies article that needs to be updated with new comment reply resource. 


* * *
### *Response Codes:*


- ***201  Created*** 

 New article comment reply resource has been successfully saved into the system. 
Response contains result of the action. 
 ***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects contained in the response!*** 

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
    "comment": {
      "type": "Available Object Definitions / articleCommentReplyEmbedComment"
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
      "comment",
      "user"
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

- ***404  Not Found*** 

 Specified article or comment resource does not exist in the system. 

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
      "author": "<author>",
      "reply": "<reply>",
      "email": "<email>",
  	"options": {
        "commentUrl": "<comment-url>",
        "subscribeAuthor": true
      }
   }' 
   -v 
   https://api.baasic.com/<version>/<api-key>/articles/<article-id>/comments/<comment-id>/replies/
  ```   

* * *
### *Available Object Definitions:*

***articleCommentReplyEmbedComment***

```
 {
    "required": [],
    "properties": {
      "approveDate": {
        "type": "ISO 8601 Format"
      },
      "article": {
        "type": "object"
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
***commentOptions***

```
 {
    "required": [],
    "properties": {
      "commentUrl": {
        "type": "string"
      },
      "subscribeAuthor": {
        "type": "boolean"
      }
    }
 }
```
* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 