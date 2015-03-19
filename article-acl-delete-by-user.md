
## DELETE : {apiKey}/articles/{articleId}/permissions/actions/{accessAction}/users/{user} 

### *Description:* 
Asynchronously deletes ACL policy assigned to the specified user and article resource. 



* * *
### *Parameters:*



- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***userName*** - Required (string). A value that uniquely identifies user for which ACL policy needs to be removed. 


- ***accessAction*** - Required (string). Action abbreviation which identifies ACL policy assigned to the specified user and article resource. Supported values are:
	- "Update"
	- "Create"
	- "Delete"
	- "Read"



- ***articleId*** - Required (UID). Article id which uniquely identifies article resource whose security privileges need to be retrieved and updated. 


* * *
### *Response Codes:*


- ***204  No Content*** 

 Requested ACL policy has been successfully removed. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action because of insufficient privileges. 

- ***404  Not Found*** 

 Specified article resource does not exist in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
   -H Authorization:"forms <token>"
   -H Accept:application/json 
   -X DELETE 
   -v 
   https://api.baasic.com/v1/<api-key>/articles/<article-id>/permissions/actions/<access-action>/users/<user-name>/
  ```   

* * *
### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 

