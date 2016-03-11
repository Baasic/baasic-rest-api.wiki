
## PUT : {version}/{apiKey}/register/activate/{activationToken} 
### *Description:* 
Asynchronously activates user account using the activation token. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***activationToken*** - Required (string). Security code which uniquely identifies user account that needs to be activated. 


* * *
### *Response Codes:*


- ***200  OK*** 

 User account has been successfully activated. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified user account does not exist in the system. 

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
   -X PUT 
   -v 
   https://api.baasic.com/<version>/<api-key>/register/activate/<activation-token>/
  ```   

* * *



### *Notes:* 
-  Activation token doesn't have absolute expiration time. With each successful request system will slide token
  expiration time. Instead of "expires_in", response will contain "sliding_window" field indicating sliding
  delta in seconds. Once the token has expired or is invalid all API requests will result in a response code
  401, even calls to public API. 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 