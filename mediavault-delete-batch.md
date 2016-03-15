
## DELETE : {version}/{apiKey}/media-vaults/batch 
### *Description:* 
Asynchronously deletes previously created media vault resources from the system. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***deleteRequests*** - Required (array). Collection of media vault delete requests which uniquely identifies media vault resources that need to be deleted. 

```
 {
  "type": "array",
  "items": {
    "id": {
      "type": "string"
    },
    "fileFormat": {
      "type": "object"
    }
  }
} 

```

* * *
### *Response Codes:*


- ***200  OK*** 

 Media vault resources have been partially deleted from the system. 

- ***204  No Content*** 

 Media vault resources have been successfully deleted from the system. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
  -X DELETE 
  -H Content-Type: application/json 
  -H Authorization:"bearer <token>"   
  -d '[
      {
          "id": "<media-vault-id>",
          "fileFormat": {
              "width": "100",
              "height": "100"
          }
      },
      {
          "id": "<media-vault-id>"
      }
  ]' 
  -v
  https://api.baasic.com/<version>/<api-key>/media-vaults/batch
  
  ```   

* * *



### *Notes:* 
-  If derived resource's format is passed, such as "width" and "height" for the image type of media vault
  resource, the operation will remove just derived resource. Otherwise, specified media vault resource and all
  its accompanying derived resources will be removed from the system. 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 