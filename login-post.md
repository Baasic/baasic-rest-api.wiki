
## POST : {version}/{apiKey}/login 
### *Description:* 
Asynchronously handles authentication request and issues access token using the OAuth2 [Resource Owner
            Password Credentials Grant scheme] (https://tools.ietf.org/html/rfc6749#section-4.3). 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***options*** - Optional (string). Comma separated list of additional options defining token behavior. Supported values
            are: &quot;session&quot; and &quot;sliding&quot;. 


* * *
### *Response Codes:*


- ***201  Created*** 

 Authentication token has been successfully created, i.e user has been successfully logged into the system. Response contains authentication token and timeout information. 

- ***400  Bad Request*** 

 For error:
              `invalid_grant`: Invalid resource owner password credential.
              `invalid_grant_lock`: Resource owner is locked.
              `unsupported_grant_type`: Unsupported grant type. 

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
   https://api.baasic.com/<version>/<api-key>/login/?options=session,sliding
  ```   

* * *



### *Notes:* 
-  *** Login Options:***
  
  1. **Session** - creates token with token session id and sets cookie with same token session id. If request
     is missing token session id cookie, a request token will be considered as invalid. This option is mostly
     useful in browsers where it is hard to securely store token.
  2. **Sliding** - token doesn't have absolute expiration time. With each successful request system will slide
     token expiration time. Instead of "expires_in", response will contain "sliding_window" field indicating
     sliding delta in seconds.
  
  Client sends application user's username and password to authenticate user. If authentication is successful
  user will receive access token which can be used to access protected resources, otherwise they will receive
  400 response with error code invalid_grant. Once the token has expired or is invalid all API requests will
  result in a response code 401, even calls to public API. Note that both options can be used in combination. 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 