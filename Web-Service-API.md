##About the Web Service API    
Our Web Service API provides users with fast and reliable access to Argus data. Developers can use the Argus Web Service API to retrieve and manage Argus content. 

###Requests    
Based on simple REST principles, our Web Service API endpoints return metadata in JSON format.       

|Verb   |Description   |
|---|---|
|GET   |Used for retrieving resources.   |
|POST   |Used for creating resources.   |  
|PUT   |Used for changing and replacing resources.   |
|DELETE   |Used for deleting resources.   |      

###Responses   
All data is received as a JSON object. The Web API [Data Model](Data Model) provides a description of all retrievable objects. 



##Web Service API Reference    

| Resource  | Description  | Supported HTTPS Method  | Resource URL  |
|---|---|---|---|
|[Audit](audit resource)   |Provides methods to examine audit history information for data objects.    |GET   |/audit/   |
|[Authentication](authentication resource)   |Provides methods to authenticate users.   |POST, GET   |/auth   |
|[Alerts](Alerts Resource)   |Provide methods to manipulate alerts.   |PUT, POST, GET, DELETE   |/alerts   |
|[Annotation](Annotation Resource)   |Provides methods to query annotations.   |GET   |/annotations   |
|[Collection](Collection Resource)   |Provides methods to collect annotation events and metric data.   |PUT, POST, GET, DELETE   |/collection   |
|[Dashboards](#Dashboards)   |Provides methods to manipulate dashboards.   |PUT, POST, GET, DELETE   |/dashboards   |
|[Discover](#Discover)   |Provides methods to discovery resources.   |GET   |/discover   |
|[History](#History)      |Provides methods to examine object history details.   |GET   |/history   |
|[Management](#Management)   |Provides methods to manage the services.   |PUT, GET   |/management   |
|[Metrics](#Metrics)   |Provides methods to query and transform metrics.   |GET   |/metrics   |
|[Namespaces](#Namespace)   |Provides methods to manipulate namespaces.   |PUT, POST, GET   |/namespaces   |
|[Users](#Users)   |Provides methods to manipulate users.   |PUT, POST, GET   |/users   |



