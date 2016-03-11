
## PUT : {version}/{apiKey}/articles/{articleId}/comments/{commentId}/replies/{id}/unreport 
### *Description:* 
Asynchronously removes reported mark from previously created article comment reply resource. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***id*** - Required (UID). Id which identifies article comment reply resource for which the reported mark needs to be removed. 


- ***commentId*** - Required (UID). Comment id which uniquely identifies comment whose reply needs to have the reported mark removed. 


- ***articleId*** - Required (string). Article which uniquely identifies article whose comment reply resource needs to have the reported mark removed. 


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
   -H Content-Length:0
   -X PUT 
   -v 
   https://api.baasic.com/<version>/<api-key>/articles/<article-id>/comments/<comment-id>/replies/<reply-id>/unreport
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 