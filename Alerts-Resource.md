***
#Web API Alert Endpoints
Provides methods to retrieve the audit trail history for an Argus object. Audit trails provide a history of changes and other events for an object.     

|Endpoint   |Method   |Description   |
|---|---|---|
|/alerts   |GET   |Returns an alert.   |
|/alerts   |POST  |Creates an alert.   |   
|/alerts/{alertId}   |GET  |Returns an alerts by its ID.   |   
|/alerts/{alertId}  |PUT  |Updates an alert having the given ID.   |   
|/alerts/{alertId}   |DELETE  |Deletes the alert having the given ID along with all its triggers and notifications.   |   
|/alerts/{alertId}/notifications   |GET   |Returns all notifications for the given alert ID.   |
|/alerts/{alertId}/notifications   |POST  |Creates new notifications for the given alert ID.   |   
|/alerts/{alertId}/notifications   |DELETE  |Deletes all notifications for the given alert ID. Associated triggers are not deleted from the alert.   |   
|/alerts/{alertId}/notifications/{notificationId}   |GET   |Returns a notifications by its ID.   |
|/alerts/{alertId}/notifications/{notificationId}   |PUT  |Updates a notification having the given notification ID if associated with the given alert ID.   |   
|/alerts/{alertId}/notifications/{notificationId}   |DELETE   |Deletes a notification having the given ID if it's associated with the given alert ID.  Associated triggers are not deleted from the alert.   |
|/alerts/{alertId}/notifications/{notificationId}/triggers   |GET   |Returns all the triggers for the given notification ID.   |
|/alerts/{alertId}/notifications/{notificationId}/triggers   |DELETE   |Disassociates all triggers from the notification having the given notification ID.  The triggers are not deleted from the alert.   |
|/alerts/{alertId}/notifications/{notificationID}/triggers/{triggerId}   |GET   |Returns a trigger by its ID only if it's associated with the given notification ID.   |    
|/alerts/{alertId}/notifications/{notificationId}/triggers/{triggerId}   |POST  |Associates the trigger having the given ID to the given notification ID. Both the trigger and the notification must be owned by the alert.   |   
|/alerts/{alertId}/notifications/{notificationId}/triggers/{triggerId}   |DELETE  |Disassociates a trigger having the given ID from the given notification ID.  The trigger is not deleted from the alert.   |   
|/alerts/{alertId}/triggers   |GET  |Returns all triggers for the given alert ID.   |   
|/alerts/{alertId}/triggers   |POST  |Creates new triggers fir the given alert ID.   |   
|/alerts/{alertId}/triggers   |DELETE  |Deletes all triggers for the given alert ID. All associations to alert notifications are also removed.   |   
|/alerts/{alertId}/triggers/{triggerId}   |GET  |Returns a trigger by its ID.   |   
|/alerts/{alertId}/triggers/{triggerId}   |PUT  |Updates a trigger having the given ID if it's associated with the given alert ID.   |   
|/alerts/{alertId}/triggers/{triggerId}   |DELETE  |Deletes a trigger having the given ID and removes any associations with the alert or notifications.   |   



##Return an Alert    
Get Argus alert information on all alerts.     

**Resource URL**   
`/alerts`

**Available Version**  
2.0     

**HTTP Methods**  
GET

**Query Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|alertname   |string   |The name of the alert.   |
|ownername   |string   |The name of the owner of the alert   |   

**Example Response Body**    



    [{
        "id": 100868,
        "createdById": 1,
        "createdDate": 1422483200579,
        "modifiedById": 1,
        "modifiedDate": 1444405128804,
        "name": "P95TRUST Alert",
        "expression": "-24h:myhost.dc0:p95trust:max",
        "cronEntry": "*/15 * * * *",
        "enabled": true,
          
    }]


##Create an Alert   
Create Argus alerts.    

**Resource URL**   
`/alerts`

**Available Version**  
2.0     

**HTTP Methods**  
POST

**Request Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|body   |alert   |   |    

##Get Specific Alerts    
Get Argus alerts by specific ID.    

**Resource URL**   
`/alerts/{alertId}`

**Available Version**  
2.0     

**HTTP Methods**  
GET    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |The unique ID of the alert object.   | 


##Update Specific Alerts    
Update Argus alerts by specific ID.    

**Resource URL**   
`/alerts/{alertId}`

**Available Version**  
2.0     

**HTTP Methods**  
PUT    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |The unique ID of the alert object.   | 

**Response Body**   
|Name   |Type   |Description   |
|---|---|---|
|body   |alert   |   | 
   

##Delete Alerts    
Delete Argus alerts by specific ID. Associated triggers are not deleted from the alert.    

**Resource URL**   
`/alerts/{alertId}`

**Available Version**  
2.0     

**HTTP Methods**  
DELETE    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 

