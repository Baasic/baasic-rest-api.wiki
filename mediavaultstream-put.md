
## PUT : {version}/{apiKey}/media-vault-streams/{id} 
### *Description:* 
Asynchronously updates previously created media vault stream. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***id*** - Required (string). Media vault id of the original media vault resource used to identify stream that needs to be updated. 


* * *
### *Response Codes:*


- ***204  No Content*** 

 Media vault stream has been successfully updated or created in the system. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified media vault resource does not exist in the system. 

- ***415  Unsupported Media Type*** 

 Request is in an unsupported format. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
  -X POST 
  -H Authorization:"bearer <token>" 
  -H Content-Type: multipart/form-data
  -F File=@[object Object] 
  -v
  https://api.baasic.com/<version>/<api-key>/media-vault-streams/<media-vault-id>
  ```   

* * *



### *Notes:* 
-  This action will replace the existing stream with a new one. Alternatively if a derived resource is being
  updated it will either create a new derived resource or replace the existing one. In order to update a
  derived resource stream, format needs to be passed (For example: "width" and "height" for the image type of
  media vault resource). 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 