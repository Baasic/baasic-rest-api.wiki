
## DELETE : {apiKey}/permissions/sections/{sectionAbrv}/actions/{actionAbrv}/users/{userName} 

### *Description:* 
Asynchronously deletes an access policy assigned to the specified user and section. 



* * *
### *Parameters:*


- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***userName*** - Required (string). A value that uniquely identifies user for which access policy needs to be removed. 


- ***actionAbrv*** - Required (string). An action abbreviation which identifies access policy that can be assigned to the specified user and section. Supported values are:
	- "Update"
	- "Create"
	- "Delete"
	- "Full"
	- "Read"



- ***sectionAbrv*** - Required (string). Section abbreviation which identifies part of the application for which security privileges can be retrieved
            and managed. Supported values are:
	- "MediaVault"
	- "ApplicationSettings"
	- "ArticleRatingModule"
	- "ValueSetStore"
	- "ArticleModule"
	- "ArticleArchiveModule"
	- "KeyValueStore"
	- "ResourceSchema"
	- "MediaCenterSecurity"
	- "Roles"
	- "MediaCenter"
	- "Users"



* * *
### *Response Codes:*


- ***204  No Content*** 

 Specified access policy has been successfully removed. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified access policy does not exist in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 


* * *
### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 

