#Working With Dashboards 

##Creating Dashboards     
To create a dashboard, click the add button on the Dashboard List homepage. To view your new dashboard, enter your last name in the search box.      

##Modifying Dashboards
To modify a previously saved dashboard, search by id number, dashboard name, description, or last name of the owner in the search box.      

##Deleting Dashboards
You need to be logged in as a user with appropriate permissions to delete a dashboard. To delete a dashboard, select the dashboard from the dashboard list, and click Delete.      

##Creating a Notification
Notification defines how you are notified when the trigger fires. Notification can be associated with more than one trigger.      

To create a notification, click the Notifications tab and then click the add button.     

Notifications are created with default data.      

Clicking the **Triggers** button displays all triggers. The triggers are associated with the notification by selecting the triggers’ IDs as shown above.     

**Metrics to Annotate** is a list of metric expressions separated by a comma. An annotation is created on these metrics when a notification is sent. These annotations can be retrieved via REST endpoint or viewed on a dashboard.     

**Cooldown Mills** defines the time period in milliseconds  over which the notification will not be sent more than once. 


Argus supports the following notifiers:     
1. **Audit notifier** writes the notification to Argus database. Subscriptions field should be left blank for Audit notifier.     
2. **Email notifier** sends an email to subscribers whose email addresses are mentioned in Subscriptions field. Subscription field contains list of email addresses separated by a comma.


