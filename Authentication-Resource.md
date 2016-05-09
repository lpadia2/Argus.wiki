##Authentication Resources


**Resource URL**   
`auth/login`     
`auth/logout`


###/auth/login    

**Description**   
Authenticates a user session.   
 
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

###/auth/logout

**Description**   
Terminates a user session.   

**Formats**  
JSON


**Available Version**  
2.0


**HTTP Methods**  
GET

**Returns**   

|Result Type   |Description   |
|---|---|
|Response code   |200   |  