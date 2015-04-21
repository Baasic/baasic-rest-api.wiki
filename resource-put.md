
## PUT : {version}/{apiKey}/resources/{schemaName}/{id} 

### *Description:* 
Asynchronously updates previously created dynamic resource. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***resource*** - Required (object). A JSON object used to update specified dynamic resource. JSON object is an unordered collection of zero or
            more key/value pairs structured using the standard JSON syntax rules. 


- ***id*** - Required (string). Id which uniquely identifies dynamic resource that needs to be updated. 


- ***schemaName*** - Required (string). Name of dynamic resource schema whose dynamic resource needs to be updated. 


* * *
### *Response Codes:*


- ***204  No Content*** 

 Requested action has been successfully processed, but the response is intentionally blank. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified dynamic resource schema or dynamic resource does not exist in the system. 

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
   -X PUT 
   -d '{
  	"id": "<resource-id>",
  	"description": "<value>"
   }' 
   -v 
   https://api.baasic.com/<version>/<api-key>/resources/<schema-name>/<resource-id>/
  ```   


***JSON***
  
 ```
  {
      "id": "rgt6lsnziA7O9T8kW6skw3",
      "description": "Dynamic Resource",
      "total": 10,
      "tags": [
        "Baasic",
        "backend"
      ]
   }
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 