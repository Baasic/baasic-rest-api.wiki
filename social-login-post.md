
## POST : {version}/{apiKey}/login/social/{provider} 

### *Description:* 
Asynchronously handles authentication request and issues access token via social login providers. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. At the moment Baasic is in Beta version, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***socialLogin*** - Required (object). Social login information. 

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

- ***provider*** - Required (string). Provider name or Id of the social login. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Authentication token has been successfully created, i.e user has been successfully logged into the system. Response contains authentication token and timeout information. 

- ***400  Bad Request*** 

 Required provider information was not found in the system or user does not exist in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 


* * *



### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 