
## DELETE : {apiKey}/articles/{articleId}/ratings 

### *Description:* 
Asynchronously deletes all article rating resources that have been created for the specified article. 



* * *
### *Parameters:*


- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***articleId*** - Required (string). Article slug or id which uniquely identifies article whose rating resources need to be deleted. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Specified article rating resources are successfully deleted from the system. Response contains total number of article ratings that have been deleted by this action. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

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
   https://api.baasic.com/v1/<api-key>/articles/<article-id>/ratings/
  ```   

* * *
### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 

