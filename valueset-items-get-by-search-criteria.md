
# GET : {apiKey}/value-sets/{setId}/items 

### *Description:* 
Asynchronously retrieves previously created value set item resources that match the specified criteria. 



* * *
### *Parameters:*


- ***apiKey*** - Required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***embed*** - Optional (string). Comma separated list of resources to be contained within the current representation. 


- ***sort*** - Optional (string). A string used to set the value set item property to sort the result collection by. For complete list of
             available properties, see the JSON representation of value set item object under the Response Codes section. 


- ***rpp*** - Optional (integer). A value used to limit the size of result set per page. 


- ***page*** - Optional (integer). A value used to se the page size, i.e. to retrieve certain value set item subset from the storage. 


- ***searchQuery*** - Optional (string). A string value used to identify value set items in the system. Only value set item whose property matches the search keyword will be listed. 


- ***setId*** - Required (string). Value set name whose items need to be retrieved. 


* * *
### *Response Codes:*


- ***200  OK*** 

 Value set item subset is successfully retrieved from the system. 

```
 {
  "required": [],
  "properties": {
    "embed": {
      "type": "string"
    },
    "item": {
      "type": "array",
      "items": {
        "$ref": "#/definitions/valueSetItem"
      }
    },
    "page": {
      "type": "integer"
    },
    "recordsPerPage": {
      "type": "integer"
    },
    "searchQuery": {
      "type": "string"
    },
    "sort": {
      "type": "string"
    },
    "totalRecords": {
      "type": "integer"
    }
  },
  "definitions": {
    "valueSetItem": {
      "required": [
        "value"
      ],
      "properties": {
        "setId": {
          "type": "UID"
        },
        "setName": {
          "type": "string"
        },
        "value": {
          "type": "string"
        },
        "dateCreated": {
          "type": "ISO 8601 Format"
        },
        "dateUpdated": {
          "type": "ISO 8601 Format"
        },
        "id": {
          "type": "UID"
        },
        "embed": []
      }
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

 Specified value set item subset does not exist in the system. 


- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 



* * *
### *Notes:* 
- Each object contains ***Links*** array property where each item in the array is a link description object which describes the link relations of the instances. The link relations are described by the ***href*** and ***templated*** properties. For more details on the HAL conventions see: [Hypertext Application Language] (http://stateless.co/hal_specification.html).

-  *** Search Details***
  
   -- See the JSON representation of value set item object under the Response Codes section for complete list of value set item properties. Note that some properties may not be searchable.
   -- Search is case-insensitive. 
