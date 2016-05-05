About the API
=====
Developers can use the Argus web service API to programmatically work with data collection, visualization, and monitoring. 
Put together, an example of the full URL to the resource is:
> https: audit/help



| Resource  | Description  | Supported HTTPS Method  | Resource URL  |
|---|---|---|---|
|[Audit](https://github.com/lpadia/Argus/wiki/Web%20Service%20API#audit-resources)   |Provides methods to examine audit history information for data objects.    |GET   |/audit/   |
|[Authentication](#Authentication)   |Provides methods to authenticate users.   |POST, GET   |/auth/   |
|[Alerts](#Alerts)   |Provide methods to manipulate alerts.   |PUT, POST, GET, DELETE   |/alerts/   |
|[Annotation](#Annotations)   |Provides methods to query annotations.   |GET   |/annotations   |
|[Collection](#Collection)   |Provides methods to collect annotation events and metric data.   |PUT, POST, GET, DELETE   |/collection/   |
|[Dashboards](#Dahsboards)   |Provides methods to manipulate dashboards.   |PUT, POST, GET, DELETE   |/dashboards/   |
|[Discover](#Discover)   |Provides methods to discovery resources.   |GET   |/discover/   |
|[History](#History)      |Provides methods to examine object history details.   |GET   |/history/   |
|[Management](#Management)   |Provides methods to manage the services.   |PUT, GET   |/management/   |
|[Metrics](#Metrics)   |Provides methods to query and transform metrics.   |GET   |/metrics/   |
|[Namespaces](#Namespace)   |Provides methods to manipulate namespaces.   |PUT, POST, GET   |/namespaces/   |
|[Users](#Users)   |Provides methods to manipulate users.   |PUT, POST, GET   |/users/   |



***
##Audit Resources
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


##Authentication Resources
Authenticates a user session. 


**Resource URL**   
`auth/login`     
`auth/logout`

**Formats**  
JSON


**Available Version**  
2.0


**HTTP Methods**  
POST

**POST Request Parameters**   

|Name   |Type   |Description   |
|---|---|---|
|body   |body   |The body had two attributes- username, password.   |  

**Example Request**    
`{"username":"abc","password":"xyz"}`