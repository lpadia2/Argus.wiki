***
##Alerts Resources
Provides methods to retrieve the audit trail history for an Argus object. Audit trails provide a history of changes and other events for an object. 


**Resource URL**   
`/audit/entity/{entityid}`

**Formats**  
JSON


**Available Version**  
2.0


**HTTP Methods**  
GET

**Get Response Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|entityid   |path   |The entity for which to retrieve the audit trail.   |
|limit   |query   |The maximum number of records to return.   |   

**Example Response Body**    



    [{
        "id": 47288762,
        "createdDate": 1447017621561,
        "message": "Updated Dashboard",
        "entityId":"298121"  
    }]
