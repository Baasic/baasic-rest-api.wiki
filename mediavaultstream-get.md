
## GET : {version}/{apiKey}/media-vault-streams/{id} 
### *Description:* 
Asynchronously retrieves previously created media vault stream from the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***id*** - Required (string). Media vault id of the original media vault resource used to identify stream that needs to be retrieved from the system. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Media vault stream is successfully retrieved from the system. 

- ***206  Partial Content*** 

 Range from a stream is successfully retrieved from the system. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified media vault resource does not exist in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
  -X GET 
  -H Authorization:"bearer <token>"   
  -v
  https://api.baasic.com/<version>/<api-key>/media-vault-streams/<media-vault-id>
  ```   

* * *



### *Notes:* 
-  If derived resource's format is passed, such as "width" and "height" for the image type of media vault resource,
   the operation will return a stream of the derived resource. Otherwise, stream of the original media vault resource
   will be retrieved.
  
   The request must include a Range header in order to retrieve the desired range from a stream. For more
   information please see [Partial Content Response Definition][].
   [Partial Content Response Definition]: [https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.7](https://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10.2.7) 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 