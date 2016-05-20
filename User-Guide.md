[Getting Started](getting Started)


#Argus User Guide
This guide aims to be the authoritative resource on how to work with 

##Using Argus
The Argus user interface provide core functionality for the service. It's written completely on top of the web services with no other dependencies. While it's designed to serve most use cases, it's understood that there may be a need to develop or integrate other visualization frameworks to serve more exoti use cases. We encourage users to do so and hope that in those cases, the default user interface can serve as a reference implementation for further development.        

###Authentication
####Loggin In     
Argus, once configured to authenticate against an LDAP endpoint provides a simple authentication form from which you log in. Simply enter your username with or without your domain suffix, along with your password. Press the enter key or click the login button to initiate the login.      
  
If authentication is successful, you are redirected to the Dashboard listing page. If authentication does not succeed, you are notified via a banner and remain on the login page.    

####Logging Out
To log out, click the Logout link in the upper right-hand corner of the screen. Once logged out, you are redirected back to the login page.     

####Data Visibility
Objects that are associated with a user, including dashboards and alerts, are only visible to the user that created the object. You can make dashboards visible publicly to all users. Only the owner has permission to modify their objects regardless of the visibility settings. Currently, this is the only sharing model that Argus provides.      

####Privileged Users  
Additional functionality such as system management is available only to privileged users. In addition to having view and modify privileges to all data within Argus, additional management functionality is also available. For more information, please see the [/management](Management Resource) service reference.     
