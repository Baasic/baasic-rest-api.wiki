
## DELETE : {version}/{apiKey}/profiles/{userId}/work/{id} 
### *Description:* 
Asynchronously deletes previously created user work resource from the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***id*** - Required (UID). User work id which uniquely identifies user work resource that needs to be deleted. 


- ***userId*** - Required (string). User profile id or display name which uniquely identifies user profile whose work resource needs to be deleted. 


* * *
### *Response Codes:*


- ***204  No Content*** 

 User work resource is successfully deleted from the system. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified user work resource does not exist in the system. 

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
   https://api.baasic.com/<version>/<api-key>/profiles/<profile-id>/work/<work-id>/
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 