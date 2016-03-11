
## DELETE : {version}/{apiKey}/subscriptions/{channel}/users/{user} 
### *Description:* 
Asynchronously unsubscribe the specified user from a whole channel. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***user*** - Required (string). Login name or e-mail of the user that needs to be unsubscribed from a whole channel. 


- ***channel*** - Required (string). Channel is convention based name for parts of the system that publish notifications to subscribers. This
            value will uniquely identify channel from which the specified user needs to be unsubscribed.  Supported values are:  
	- &quot;article&quot;
	- &quot;article/archive&quot;
	- &quot;article/comment-posted&quot;
	- &quot;article/comment-reported&quot;
	- &quot;article/comment-requires-moderation&quot;
	- &quot;article/publish&quot;
	- &quot;article/publish/tag&quot;
	- &quot;articletag&quot;
	- &quot;media-vault/storage/delete&quot;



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

 Specified user does not exist in the system. 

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
   https://api.baasic.com/<version>/<api-key>/subscriptions/<channel-id>/users/<username-email>/
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 