
## DELETE : {apiKey}/subscriptions/{segment}/{id}/users/{user} 

### *Description:* 
Asynchronously unsubscribe the specified user from a particular segment&#39;s resource. 


* * *
### *Parameters:*


- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***user*** - Required (string). Login name or e-mail of the user that needs to be unsubscribed from a segment&#39;s resource. 


- ***id*** - Required (string). Id which uniquely identifies resource from which the specified user needs to be unsubscribed. 


- ***segment*** - Required (string). Segment is convention based name for parts of the system, modules, cross-cutting modules, etc. This value
            will uniquely identify segment whose resource subscription needs to be updated.  Supported values are:  
	- "article"
	- "article/archive"
	- "article/publish"
	- "article/publish/tag"
	- "articletag"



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

 Specified segment&#39;s resource or user does not exist in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
   -H Authorization:"forms <token>"
   -X DELETE 
   -v 
   https://api.baasic.com/v1/<api-key>/subscriptions/<segment-id>/<resource-id>/users/<username-email>/
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 