
## DELETE : {apiKey}/users/{username} 

### *Description:* 
Asynchronously deletes previously created user resource from the system. 



* * *
### *Parameters:*


- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***username*** - Required (string). A login name which uniquely identifies an application user whose account needs to be deleted. 


* * *
### *Response Codes:*


- ***204  No Content*** 

 User resource is successfully deleted from the system. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified user resource does not exist in the system. 

- ***409  Conflict*** 

 User tried to delete his own account. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 


* * *
### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 

