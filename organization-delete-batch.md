
## DELETE : {version}/{apiKey}/lookups/organizations/batch 
### *Description:* 
Asynchronously deletes previously created organization resources from the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***organizationIds*** - Required (string array). Collection of organization ids which uniquely identifies organization resources that need to be deleted. 


* * *
### *Response Codes:*


- ***204  No Content*** 

 Organization resources are successfully deleted from the system. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Some of the specified organization resources cannot be found in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
   -H Authorization:"bearer <token>"
   -X DELETE 
   -d '{
  	"<id1>",
      "<id2>"
   }' 
   -v 
   https://api.baasic.com/<version>/<api-key>/lookups/organizations/batch/
  ```   

* * *



### *Notes:* 
-  The maximum organization collection size is 50 ids. 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 