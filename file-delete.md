
## DELETE : {version}/{apiKey}/files/{id} 
### *Description:* 
Asynchronously deletes one or many file resources from the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***id*** - Required (string). File id of the original file resource used to identify file resources on which delete action should be performed. 


* * *
### *Response Codes:*


- ***204  No Content*** 

 One or many file resources have been successfully deleted from the system. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified file resource does not exist in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
  -X DELETE 
  -H Authorization:"bearer <token>" 
  -v
  https://api.baasic.com/<version>/<api-key>/<api-key>/files/<file-id>/
  
  ```   

* * *



### *Notes:* 
-  If derived resource's format is passed, such as "width" and "height" for the image type of file resource,
  the operation will remove just requested derived resource. Otherwise, specified file and all its
  accompanying derived resources will be removed from the system. 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 