***
#Web API Namespace Endpoints      
Provides methods for namespaces.  

|Endpoint  |Method  |Description  |
|---|---|---|
|[/namespace](#namespaces)  |GET  |Returns namespaces owned by user.  |   
|[/namespace](#create-namespaces)  |POST   |Creates a new namespace.  |
|[/namespace/{namespaceId}](#update-namespaces)  |PUT   |Updates a namespace.  |
|[/namespace/{namespaceId}/users](#update-users)  |PUT   |update users who are allowed to use this namespace.  |

##Namespaces
Returns namespaces owned by user.  

**Resource URL**     
`/namespace`     

**Available Version**     
2.0     

**Parameters**    
No parameters needed.    

##Create Namespaces
Creates a new namespace. 

**Resource URL**     
`/namespace`     

**Available Version**     
2.0     

**Body Parameters**     

|Name  |Type  |Description  |
|---|---|---|
|namespace  |body  |null  |    

##Update Namespaces
Returns namespaces owned by user.  

**Resource URL**     
`/namespace/{namespaceId}`     

**Available Version**     
2.0     

**Path Parameters**     

|Name  |Type  |Description  |
|---|---|---|
|namespaceId  |biginteger  |null  |    

**Response Body**


##Upadate Users
Update users who are allowed to use this namespace.

**Resource URL**     
`/namespace/{namespaceId}/users`     

**Available Version**     
2.0     

**Path Parameters**     

|Name  |Type  |Description  |
|---|---|---|
|namespaceId  |biginteger  |null  |    

**Response Body**
