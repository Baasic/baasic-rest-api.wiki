
## DELETE : {version}/{apiKey}/articles/{articleId}/tags/{id} 

### *Description:* 
Asynchronously deletes an article tag resource that has been established for the specified article. 


* * *
### *Parameters:*
 - ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***id*** - Required (string). A slug or id which uniquely identifies article tag resource that needs to be deleted. 


- ***articleId*** - Required (string). Article slug or id which uniquely identifies article whose tag resource needs to be deleted. 


* * *
### *Response Codes:*


- ***204  No Content*** 

 Article tag resource is successfully deleted from the system. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified article tag or article resource does not exist in the system. 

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
   https://api.baasic.com/<version>/<api-key>/articles/<article-id>/tags/<tag-id>/
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 