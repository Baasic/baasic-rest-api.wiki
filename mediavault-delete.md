
## DELETE : {version}/{apiKey}/media-vaults/{id} 
### *Description:* 
Asynchronously deletes one or many media vault resources from the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***id*** - Required (string). Media vault id of the original media vault resource used to identify media vault resources on which delete
            action should be performed. 


* * *
### *Response Codes:*


- ***204  No Content*** 

 Media vault resource has been successfully deleted from the system. 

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
  -X DELETE 
  -H Authorization:"bearer <token>"   
  -v
  https://api.baasic.com/<version>/<api-key>/media-vaults/<media-vault-id>
  
  ```   

* * *



### *Notes:* 
-  If derived resource's format is passed, such as "width" and "height" for the image type of media vault
  resource, the operation will remove just requested derived resource. Otherwise, specified media vault
  resource and all its accompanying derived resources will be removed from the system. 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 