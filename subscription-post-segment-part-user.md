
## POST : {version}/{apiKey}/subscriptions/{segment}/{id}/users/{user} 

### *Description:* 
Asynchronously subscribes the specified user to a particular segment&#39;s resource. 


* * *
### *Parameters:*
 - ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***user*** - Required (string). Username or e-mail of the user that needs to be subscribed to a segment&#39;s resource. 


- ***id*** - Required (string). Id which uniquely identifies resource that specified user needs to be subscribed to. 


- ***segment*** - Required (string). Segment is convention based name for parts of the system, modules, cross-cutting services. This value
            will uniquely identify segment whose resource subscription needs to be updated.  Supported values are:  
	- &quot;article&quot;
	- &quot;article/archive&quot;
	- &quot;article/publish&quot;
	- &quot;article/publish/tag&quot;
	- &quot;articletag&quot;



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

- ***409  Conflict*** 

 Requested action could not be carried out because of a conflict in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
   -H Authorization:"forms <token>"
   -H Content-Type:application/json  
   -H Content-Length:0
   -X POST 
   -v 
   https://api.baasic.com/<version>/<api-key>/subscriptions/<segment-id>/<resource-id>/users/<username-email>/
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 