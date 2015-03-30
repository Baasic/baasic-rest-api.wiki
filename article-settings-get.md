
## GET : {version}/{apiKey}/article-settings 

### *Description:* 
Asynchronously retrieves article settings from the system. 


* * *
### *Parameters:*
 - ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Article settings are successfully retrieved from the system. 
Response contains result of the action. 
```
 {
  "required": [],
  "properties": {
    "allowArchive": {
      "type": "boolean"
    },
    "allowComments": {
      "type": "boolean"
    },
    "allowRating": {
      "type": "boolean"
    },
    "allowSubscription": {
      "type": "boolean"
    },
    "allowTags": {
      "type": "boolean"
    },
    "allowUploads": {
      "type": "boolean"
    },
    "autoSaveDraft": {
      "type": "boolean"
    },
    "autoSaveDraftPeriod": {
      "type": "integer"
    },
    "commentAllowSubscription": {
      "type": "boolean"
    },
    "commentEnableSPAMDetection": {
      "type": "boolean"
    },
    "commentNotifyPostAuthor": {
      "type": "boolean"
    },
    "commentNotifyPostAuthorCC": {
      "type": "string"
    },
    "commentNotifyRequireModeration": {
      "type": "boolean"
    },
    "commentRequireModeration": {
      "type": "boolean"
    },
    "defaultContentFormat": {
      "type": "string"
    },
    "logSubscriptionNotifications": {
      "type": "boolean"
    },
    "notifyAuthorOnNewSubscriptions": {
      "type": "boolean"
    },
    "notifyAuthorOnNewSubscriptionsCC": {
      "type": "string"
    },
    "uploadAllowedExtensions": {
      "type": "string"
    },
    "uploadLogNotifications": {
      "type": "boolean"
    },
    "uploadNotifyRequireModeration": {
      "type": "boolean"
    },
    "uploadNotifyRequireModerationCC": {
      "type": "string"
    },
    "uploadRequireModeration": {
      "type": "boolean"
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
    "embed": []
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
   https://api.baasic.com/<version>/<api-key>/article-settings/
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 