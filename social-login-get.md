
## GET : {version}/{apiKey}/login/social/{provider} 
### *Description:* 
Asynchronously retrieves Social Login information for the specified provider. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***returnUrl*** - Required (string). Redirect Uri for the provider which will be used when the user is redirected back to the application. 


- ***provider*** - Required (string). Provider name or id for which the login URL should be generated. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Social Login information is successfully retrieved from the system. 
Response contains result of the action. 

```
 {
  "required": [],
  "properties": {
    "hasEmail": {
      "type": "boolean"
    },
    "redirectUri": {
      "type": "string"
    }
  }
} 

```

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified provider was not found in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
   -H Accept:application/json 
   -X GET 
   -v 
   https://api.baasic.com/<version>/<api-key>/login/social/<provider>/?returnUrl=<returnUrl>
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 