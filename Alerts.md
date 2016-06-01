[User Guide](User Guide)

#Working with Alerts
Argus evaluates alerts on metric data and notifies users when trigger thresholds are exceeded. Once created, alerts are scheduled and executed as per the CRON entry specified at the time of alert creation. The alert is associated with at least one trigger and one notification. The trigger can be associated with more than one notification and a notification can be associated with more than one trigger.     

##Getting Started with Alerts
You can access the Alert interface via the link at the top of the Argus interface.      

##Creating an Alert
1. To create an Alert, click the Alerts tab on the Argus homepage and then click the **add** button. 
2. The alert is created with default data under Alert List. 
3. To edit default values, click the alert name. 

**CRON Entry** is used by Argus scheduler to schedule the alert. It represents the time and frequency of alert evaluation.     

**Expression** is used to retrieve the metric data to evaluate the triggering conditions. 

##Creating a Trigger
A Trigger defines a threshold value. The trigger types consist of less than, greater than, and equal to; the time period over which the triggering condition is met to send a notification. 

>**NOTE**: A trigger can be associated with more than one notification.      
 
1. To create a **trigger**, click Triggers and then click the **add** button.      
2. A Trigger is created by selecting the **Triggers** tab then clicking the **add** button.     
3. A trigger is created with default data. **Inertia Mills** is a time period in milliseconds for which the trigger condition is meant to send a notification. 


**Primary Threshold**        
**Secondary Threshold**

##Creating a Notification
Notifications define how you are notified when a trigger fires. Notifications can be associated with more than one trigger.     
     
1. To create a notification, click the **Notifications** tab and then click the **add** button.       
2. Notifications are created with default data.     
3. Clicking the **Triggers** button displays all triggers. The triggers are associated with the notification by selecting the triggers’ IDs.     

**Metrics to Annotate** is a list of metric expressions separated by a comma. An annotation is created on these metrics when a notification is sent. These annotations can be retrieved via REST endpoint or viewed on a dashboard.     


**Cooldown Mills** defines the time period in milliseconds when the notification is not to be sent more than once.     



Argus supports the following notifiers: 

- **Audit notifier**  writes the notification to Argus database. Subscriptions field are left blank for Audit notifier.
- **Email notifier** sends an email to subscribers whose email addresses are mentioned in Subscriptions field. The subscription field contains a list of email addresses separated by a comma.











