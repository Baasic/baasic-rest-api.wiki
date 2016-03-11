
## POST : {version}/{apiKey}/subscriptions/{channel}/{id}/users/{user} 
### *Description:* 
Asynchronously subscribes the specified user to a particular channel&#39;s resource. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***user*** - Required (string). Username or e-mail of the user that needs to be subscribed to a channel&#39;s resource. 


- ***id*** - Required (string). Id which uniquely identifies resource that specified user needs to be subscribed to. 


- ***channel*** - Required (string). Channel is convention based name for parts of the system that publish notifications to subscribers. This
            value will uniquely identify channel whose resource subscription needs to be updated.  Supported values are:  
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

 Specified channel&#39;s resource or user does not exist in the system. 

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
   -X POST 
   -v 
   https://api.baasic.com/<version>/<api-key>/subscriptions/<channel-id>/<resource-id>/users/<username-email>/
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 