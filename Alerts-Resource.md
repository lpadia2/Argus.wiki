***
#Web API Alert Endpoints
Provides methods to retrieve the audit trail history for an Argus object. Audit trails provide a history of changes and other events for an object.     

|Endpoint   |Method   |Description   |
|---|---|---|
|[/alerts](#return-an-alert)   |GET   |Returns an alert.   |
|[/alerts](#create-an-alert)   |POST  |Creates an alert.   |   
|[/alerts/{alertId}](#get-specific-alerts)   |GET  |Returns an alerts by its ID.   |   
|[/alerts/{alertId}](#update-specific-alerts)  |PUT  |Updates an alert having the given ID.   |   
|[/alerts/{alertId}](#delete-alerts)   |DELETE  |Deletes the alert having the given ID along with all its triggers and notifications.   |   
|[/alerts/{alertId}/notifications](#get-notifications-for-specific-alerts)   |GET   |Returns all notifications for the given alert ID.   |
|[/alerts/{alertId}/notifications](#create-notifications-for-specific-alerts)   |POST  |Creates new notifications for the given alert ID.   |   
|[/alerts/{alertId}/notifications](#delete-notifications-for-alerts)   |DELETE  |Deletes all notifications for the given alert ID.    |   
|[/alerts/{alertId}/notifications/{notificationId}](#get-specific-notifications)   |GET   |Returns a notifications by its ID.   |
|[/alerts/{alertId}/notifications/{notificationId}](#update-specific-notifications)   |PUT  |Updates a notification having the given notification ID if associated with the given alert ID.   |   
|/alerts/{alertId}/notifications/{notificationId}   |DELETE   |Deletes a notification having the given ID if it's associated with the given alert ID.   |
|/alerts/{alertId}/notifications/{notificationId}/triggers   |GET   |Returns all the triggers for the given notification ID.   |
|/alerts/{alertId}/notifications/{notificationId}/triggers   |DELETE   |Disassociates all triggers from the notification having the given notification ID.   |
|/alerts/{alertId}/notifications/{notificationID}/triggers/{triggerId}   |GET   |Returns a trigger by its ID only if it's associated with the given notification ID.   |    
|/alerts/{alertId}/notifications/{notificationId}/triggers/{triggerId}   |POST  |Associates the trigger having the given ID to the given notification ID.  |   
|/alerts/{alertId}/notifications/{notificationId}/triggers/{triggerId}   |DELETE  |Disassociates a trigger having the given ID from the given notification ID.   |   
|/alerts/{alertId}/triggers   |GET  |Returns all triggers for the given alert ID.   |   
|/alerts/{alertId}/triggers   |POST  |Creates new triggers fir the given alert ID.   |   
|/alerts/{alertId}/triggers   |DELETE  |Deletes all triggers for the given alert ID.    |   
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

##Get Notifications for Specific Alerts    
Get Argus notifications for alerts by specific ID. Associated triggers are not deleted from the alert.    

**Resource URL**   
`/alerts/{alertId}/notifications`

**Available Version**  
2.0     

**HTTP Methods**  
GET    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 


##Create Notifications for Specific Alerts    
Create notifications for an alert by the unique ID.     

**Resource URL**   
`/alerts/{alertId}/notifications`

**Available Version**  
2.0     

**HTTP Methods**  
POST    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 

**Response Body**

|Name   |Type   |Description   |
|---|---|---|
|body   |notification   |   | 


##Delete Notifications for Alerts    
Delete all notifications for a specific alert Id. Associated triggers are not deleted from the alert. 

**Resource URL**   
`/alerts/{alertId}/notifications`

**Available Version**  
2.0     

**HTTP Methods**  
DELETE    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 


##Get Specific Notifications    
Get notifications by unique ID. 

**Resource URL**   
`/alerts/{alertId}/notifications/{notificationId}`

**Available Version**  
2.0     

**HTTP Methods**  
GET    

**Path Parameter**   

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   | 


##Update Specific Notifications     
Update a notification having a given notification ID if associated with the given alert ID.  

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}`       

**Available Version**      
2.0     

**HTTP Method**   
PUT    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |

**Response Body**    

|Name   |Type   |Description   |
|---|---|---|
|body   |notification   |   |     


##Delete Specific Notifications     
Delete a notification with a specific ID if associated with the given alert ID.  

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}`       

**Available Version**      
2.0     

**HTTP Method**   
DELETE    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |


##Get Triggers for Specific Notifications     
Get all the triggers for the given notification ID.     

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}/triggers`       

**Available Version**      
2.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |


##Delete Triggers From Specific Notifications     
Disassociate all triggers from the notification having the given notification ID.

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}/triggers`       

**Available Version**      
2.0     

**HTTP Method**   
DELETE    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |

##Get Specific Triggers for Specific Notifications      
Get a trigger by its ID only if it's associated with the given notification ID. 

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}/triggers/{triggerId}`       

**Available Version**      
2.0     

**HTTP Method**   
GET    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |    
|triggerId   |biginteger   |   |
    

##Associates      
Get a trigger by its ID only if it's associated with the given notification ID. 

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}/triggers/{triggerId}`       

**Available Version**      
2.0     

**HTTP Method**   
POST    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |    
|triggerId   |biginteger   |   |     


##Disassociate a Trigger From a Notification     
Disassociate a trigger having the given ID from the given notification ID. The trigger is not deleted from the alert. 

**Resource URL**     
`/alerts/{alertId}/notifications/{notificationId}/triggers/{triggerId}`       

**Available Version**      
2.0     

**HTTP Method**   
DELETE    

**Path Parameter**    

|Name   |Type   |Description   |
|---|---|---|
|alertId   |biginteger   |   | 
|notificationId   |biginteger   |   |    
|triggerId   |biginteger   |   |