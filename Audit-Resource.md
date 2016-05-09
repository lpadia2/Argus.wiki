***
Provides methods to retrieve the audit trail history for an Argus object. Audit trails provide a history of changes and other events for an object. 


##Resource URL   
[/audit/{id}](###/audit/{id})     
[/audit/entity/{entityid}](###/audit/entity/{entityid})    

###/audit/{id}
**Description**    
Returns the audit trail for a given Id.

**Formats**  
JSON


**Available Version**  
2.0


**HTTP Methods**  
GET

**Get Response Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|id   |biginteger   |The ID name of the audit trail.   |


**Example Response Body**    



    [{
        "id": 47288762,
        "createdDate": 1447017621561,
        "message": "Updated Dashboard",
        "entityId":"298121"  
    }]

***   
###/audit/entity/{entityid}    

**Description**
Returns the audit trails for an entity.    

**Formats**   
JSON    

**Available Version**    
2.0    

**HTTP Methods**   
GET    

**Get Response Parameter**   
 
|Name   |Type   |Description   |
|---|---|---|
|entityid   |biginteger   |The entity for which to retrieve the audit trail.   |
|limit   |biginteger   |The maximum number of records to return.   |     