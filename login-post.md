
## POST : {apiKey}/login 

### *Description:* 
Asynchronously handles authentication request according to the specified login type and options. 


* * *
### *Parameters:*


- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***options*** - Optional (string). Comma separated list of options used to setup authentication token with cookie session. Supported values
             are: &quot;session&quot; and &quot;sliding&quot;. 


- ***type*** - Optional (string). A login type which defines how the user authenticates into the system. Supported values are: &quot;oauth&quot; and &quot;forms&quot;. 


* * *
### *Response Codes:*


- ***201  Created*** 

 Authentication token has been successfully created, i.e user has been successfully logged into the system. Response contains authentication token and timeout information. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires valid credentials. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***409  Conflict*** 

 Requested action could not be carried out because of a conflict in the system. 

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
   -v 
   https://api.baasic.com/v1/<api-key>/login/?type=forms&options=session,sliding
  ```   

* * *



### *Notes:* 
-  ***Login Types:***
  
   1. Oauth - allows third-party access to the Baasic resources without sharing login credentials and
   2. Forms - requires login credentials for access to the Baasic resources.
  
   ***Login Options:***
  
   1. Session - user gets token which expires within a time period designated by the system and
   2. Sliding - user gets session cookie with a timeout and sliding expiration renewal; with each successful client request timeout period restarts.
   
   Once the token has reached a timeout, all subsequent API requests will result in a response code. A code of 401 indicates an expired, i.e. invalid token. To perform an user authentication the client request must include token and session identifier when using the "Sliding" option. Note that both options can be used in combination. 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 