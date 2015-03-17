
## POST : {apiKey}/schemas/generate 

### *Description:* 
Asynchronously generates dynamic schema from the specified JSON object. 



* * *
### *Parameters:*


- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***jsonObject*** - Required (object). Unordered collection of key value pairs used to specify dynamic schema definition. 

```
 {
  "required": [],
  "properties": {}
} 

```

* * *
### *Response Codes:*


- ***201  Created*** 

 JSON based dynamic schema has been successfully generated. 
Response contains result of the action. 
```
 {
  "required": [],
  "properties": {}
} 

```

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***409  Conflict*** 

 Requested action could not be carried out because of a conflict in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 


* * *
### *Notes:* 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 

