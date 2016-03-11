
## DELETE : {version}/{apiKey}/permissions/sections/{sectionAbrv}/actions/{actionAbrv}/users/{userName} 
### *Description:* 
Asynchronously deletes an access policy assigned to the specified user and section. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***userName*** - Required (string). A value that uniquely identifies user for which access policy needs to be removed. 


- ***actionAbrv*** - Required (string). An action abbreviation which identifies access policy that can be assigned to the specified user and section.  Supported values are:  
	- &quot;Create&quot;
	- &quot;Delete&quot;
	- &quot;Full&quot;
	- &quot;Read&quot;
	- &quot;Update&quot;



- ***sectionAbrv*** - Required (string). Section abbreviation which identifies part of the application for which security privileges can be retrieved
            and managed. 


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

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
   -H Authorization:"bearer <token>"
   -X DELETE 
   -v 
   https://api.baasic.com/<version>/<api-key>/permissions/sections/<section-name>/actions/<access-action>/users/<username>/
  ```   

* * *



### *Notes:* 
-  To manage ACL permissions “Full” access action should be granted. "Full" access action overrides the
  object-level ACL permissions granting you unrestricted access to end-point and object-level resources. 
- Access sections supported by the system:  
	- &quot;ApplicationSettings&quot;
	- &quot;ArticleArchiveModule&quot;
	- &quot;ArticleCommentModule&quot;
	- &quot;ArticleModule&quot;
	- &quot;ArticleRatingModule&quot;
	- &quot;ArticleSubscriptionModule&quot;
	- &quot;Files&quot;
	- &quot;KeyValueStore&quot;
	- &quot;ResourceSchema&quot;
	- &quot;Roles&quot;
	- &quot;Users&quot;
	- &quot;ValueSetStore&quot;
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 