
## POST : {apiKey}/subscriptions/{segment}/{id}/users/{user} 

### *Description:* 
Asynchronously subscribes the specified user to a particular segment&#39;s resource. 



* * *
### *Parameters:*


- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***user*** - Required (string). Username or e-mail of the user that needs to be subscribed to a segment&#39;s resource. 


- ***id*** - Required (string). A value that uniquely identifies resource that specified user needs to be subscribed to. 


- ***segment*** - Required (string). Segment is convention based name for parts of the system, modules, cross-cutting modules, etc. This value
            will uniquely identify segment whose resource subscription needs to be updated. Supported values are:
	- "article"
	- "articletag"
	- "article/archive"
	- "article"
	- "article/publish/tag"
	- "articletag"
	- "articletag"
	- "article"
	- "article/publish"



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

 Specified segment&#39;s resource and/or user does not exist in the system. 

- ***409  Conflict*** 

 Requested action could not be carried out because of a conflict in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 


* * *
### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 

