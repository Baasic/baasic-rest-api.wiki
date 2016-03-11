
## PUT : {version}/{apiKey}/articles/{articleId}/comments/{commentId}/replies/{id}/approve 
### *Description:* 
Asynchronously approves previously created article comment reply resource. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***options*** - Required (object). Notification configuration used to control the article comment recourse access when managing notification distribution. 

```
 {
  "required": [],
  "properties": {
    "commentUrl": {
      "type": "string"
    }
  }
} 

```

- ***id*** - Required (UID). Id which identifies article comment reply resource that needs to be approved. 


- ***commentId*** - Required (UID). Comment id which uniquely identifies comment whose reply resource needs to be approved. 


- ***articleId*** - Required (string). Article which uniquely identifies article whose comment reply resource needs to be approved. 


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

 Specified article, comment or reply resource does not exist in the system. 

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
      "commentUrl": "<comment-url>"
   }' 
   -v 
   https://api.baasic.com/<version>/<api-key>/articles/<article-id>/comments/<comment-id>/replies/<reply-id>/approve
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 