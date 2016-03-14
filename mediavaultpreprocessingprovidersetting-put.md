
## PUT : {version}/{apiKey}/media-vault-preprocessing-settings/{id} 
### *Description:* 
Asynchronously updates previously defined media vault preprocessing provider settings. 


* * *
### *Parameters:*
- ***version*** - Required (string). A value used to indicate which version of the Baasic API to use. Baasic is in Beta version at the moment, so "beta" option should be specified.

- ***apiKey*** - required (string). A value that uniquely identifies user&#39;s application on the system. 


- ***mediaVaultPreprocessingProviderSetting*** - Required (object). A media vault preprocessing provider settings object used to update specified media vault preprocessing
            provider settings in the system. 

```
 {
  "required": [
    "abrv",
    "name"
  ],
  "properties": {
    "abrv": {
      "type": "string"
    },
    "name": {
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

```

- ***id*** - Required (string). Preprocessing provider id which uniquely identifies preprocessing provider whose settings need to be updated. 


* * *
### *Response Codes:*


- ***204  No Content*** 

 Specified media vault preprocessing provider settings have been successfully updated in the system. 

- ***400  Bad Request*** 

 Requested action could not be understood by the system. 

- ***401  Unauthorized*** 

 Requested action requires authentication. 

- ***403  Forbidden*** 

 System refuses to fulfill the requested action. 

- ***404  Not Found*** 

 Specified media vault preprocessing provider settings could not be found in the system. 

- ***500  Internal Server Error*** 

 A generic error has occurred on the system. 

* * *
### *Code Examples:*



***CURL***
  
 ```
  curl 
  -X PUT 
  -H Content-Type: application/json
  -H Authorization:"bearer <token>"   
  -d '{
      "abrv": "image-preprocessor",
      "name": "Image Preprocessor",
      "options": {
          "cropMode": ["fit", "fill", "scale"],
          "faceDetection": [true, false]
      },
      "settings": {
          "cropMode": "fit",
          "faceDetection": false
      }
 }' 
  -v
  https://api.baasic.com/<version>/<api-key>/media-vault-preprocessing-settings/<preprocessing-settings-id>
  ```   

* * *



### *Notes:* 
-  The request provides the means to setup configuration of preprocessing providers when manipulating media
  vault resources. For example, supported image preprocessing configuration can be defined as follows:
  - "cropMode": ["fill", "fit", "scale"];
  - "faceDetection": [true, false]. 
- JSON and HAL+JSON http formats are supported for this resource. For more details on the HAL+JSON conventions please visit one of the following resources [JSON Schema Hypermedia](http://json-schema.org/latest/json-schema-hypermedia.html) or [HAL Specification](http://stateless.co/hal_specification.html). 