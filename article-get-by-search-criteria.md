
## GET : {version}/{apiKey}/articles 
### *Description:* 
Asynchronously retrieves article resources that match the specified criteria. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***embed*** - Optional (string). Comma separated list of resources to be contained within the current representation. 


- ***sort*** - Optional (string). A string used to set the article property to sort the result collection by. For complete list of available
            properties, see the JSON representation of article object under the Response Codes section. 


- ***rpp*** - Optional (integer). A value used to limit the size of result set per page. 


- ***page*** - Optional (integer). A value used to set the page number, i.e. to retrieve certain article subset from the storage. 


- ***tags*** - Optional (string). A value used to restrict the search to article resources with these tags. Multiple tags should be comma separated. 


- ***statuses*** - Optional (string). Comma separated list of article statuses that specify where search should be done.  Supported values are:  
	- &quot;Draft&quot; = 1
	- &quot;Published&quot; = 2
	- &quot;Archive&quot; = 4



- ***endDate*** - Optional (ISO 8601 Format). A value used to specify the article creation, publish or archive date until (and including) which article
            resource collection should be returned. 


- ***startDate*** - Optional (ISO 8601 Format). A value used to specify the article creation, publish or archive date starting from which article resource
            collection should be returned. 


- ***searchQuery*** - Optional (string). A string referencing article properties using the phrase or BQL (Baasic Query Language) search. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Article subset is successfully retrieved from the system. 
Response contains result of the action. 
 ***Please check the [Available Object Definitions](#available-object-definitions) documentation part for more details on expected structure of objects contained in the response!*** 

```
 {
  "required": [],
  "properties": {
    "embed": [],
    "item": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/article"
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
    "article": {
      "required": [],
      "properties": {
        "allowComments": {
          "type": "boolean"
        },
        "archiveDate": {
          "type": "ISO 8601 Format"
        },
        "author": {
          "type": "Available Object Definitions / author"
        },
        "authorId": {
          "type": "UID"
        },
        "comments": {
          "type": "array",
          "items": {
            "$ref": "Available Object Definitions / articleEmbedComment"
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
            "$ref": "Available Object Definitions / rating"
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
            "$ref": "Available Object Definitions / tag"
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
        "embed": [
          "author",
          "comments",
          "ratings",
          "tags"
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
   https://api.baasic.com/<version>/<api-key>/articles/?searchQuery=<search-phrase>&statuses=draft,archive,published&page=1&rpp=10&sort=dateUpdated|desc&embed=Author,Tags,Comments,Ratings
  ```   

* * *
### *Available Object Definitions:*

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
***articleEmbedComment***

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
      "replies": {
        "type": "array",
        "items": {
          "type": "object"
        }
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
***rating***

```
 {
    "required": [],
    "properties": {
      "articleId": {
        "type": "UID"
      },
      "rating": {
        "type": "integer"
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
***tag***

```
 {
    "required": [],
    "properties": {
      "slug": {
        "type": "string"
      },
      "sortOrder": {
        "type": "integer"
      },
      "tag": {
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