[User Guide](User Guide)

#Working With Alerts
Argus evaluates alerts on metric data and notifies users when trigger thresholds are exceeded. Once created, alertes will be scheduled and executed as per the CRON entry specified at the time of alert creation. The alert is associated with at least one trigger and one notification. The trigger may be associated with more than one notification and notification may be associated with more than one trigger.     

##Getting Started with Alerts
You can access the Alert interface via the link at the top of the Argus interface.      

##Creating an Alert
To create an Alert, click the Alerts tab on the Argus homepage and then click the **add** button. The alert is created with default data under Alert List. To edit default values, click the alert name. 

**CRON Entry** is used by Argus scheduler to schedule the alert. It represents the time and frequency of alert evaluation.     

**Expression** is used to retrieve the metric data in order to evaluate the triggering conditions. 

##Creating a Trigger
A Trigger defines a threshold value. The trigger types consist of less than, greater than, and equal to; the time period over which the triggering condition is met to send a notification. 

>**NOTE**: A trigger can be associated with more than one notification.      
 
To create a **trigger**, click Triggers and then click the **add** button.      


Trigger will be created by selecting the **Triggers** tab then clicking the **add** button.     


A trigger is created with default data. **Inertia Mills** is a time period in milliseconds for which the trigger condition is met to send a notification. 


**Primary Threshold**        
**Secondary Threshold**

##Creating a Notification
Notification defines how you are notified when the trigger fires. 

>**NOTE**: Notifications can be associated with more than one trigger.     
     
To create a notification, click the **Notifications** tab and then click the **add** button.       

Notifications are created with default data.     


Clicking the **Triggers** button displays all triggers. The triggers are associated with the notification by selecting the triggers’ IDs as shown above.     

**Metrics to Annotate** is a list of metric expressions separated by a comma. An annotation is created on these metrics when a notification is sent. These annotations can be retrieved via REST endpoint or viewed on a dashboard.     

**Cooldown Mills** defines the time period in milliseconds  over which the notification will not be sent more than once.     

Argus supports the following notifiers: 

1. **Audit notifier**  writes the notification to Argus database. Subscriptions field should be left blank for Audit notifier.
2. **Email notifier** sends an email to subscribers whose email addresses are mentioned in Subscriptions field. Subscription field contains list of email addresses seperated by comma.











