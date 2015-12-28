
## DELETE : {version}/{apiKey}/articles/{articleId}/comments/{commentId}/replies 
### *Description:* 
Asynchronously deletes all article comment reply resources that have been created for the specified comment. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***commentId*** - Required (UID). Comment id which uniquely identifies comment whose reply resources need to be deleted. 


- ***articleId*** - Required (string). Article id which uniquely identifies article whose comment reply resources need to be deleted. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Specified article comment reply resources are successfully deleted from the system. Response contains total number of article comments replies that have been deleted by this action. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified article or comment resource does not exist in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
   -H Authorization:"bearer <token>"
   -X DELETE 
   -v 
   https://api.baasic.com/<version>/<api-key>/articles/<article-id>/comments/<comment-id>/replies/
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 