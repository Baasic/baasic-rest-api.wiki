
## POST : {version}/{apiKey}/login/social/{provider} 
### *Description:* 
Asynchronously handles authentication request and issues access token via social login providers. New users
            will be added to the default user roles set in the application settings. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***socialLogin*** - Required (object). Object used to identify social login information. 

```
 {
  "required": [],
  "properties": {
    "activationUrl": {
      "type": "string"
    },
    "code": {
      "type": "string"
    },
    "email": {
      "type": "string"
    },
    "oAuthToken": {
      "type": "string"
    },
    "oAuthVerifier": {
      "type": "string"
    },
    "password": {
      "type": "string"
    },
    "returnUrl": {
      "type": "string"
    }
  }
} 

```

- ***provider*** - Required (string). Provider name or Id which uniquely identifies social login for which access token should be issued. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Authentication token has been successfully created, i.e user has been successfully logged into the system. Response contains authentication token and timeout information. 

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
   -H Content-Type:application/json  
   -H Content-Length:0
   -X POST 
   -d '{
  	"Code": "<code>",
  	"returnUrl": "<returnUrl>"
   }' 
   -v 
   https://api.baasic.com/<version>/<api-key>/login/social/<provider>/
  ```   

* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 