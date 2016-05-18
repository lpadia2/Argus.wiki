#Working With Alerts
Argus evaluates alerts on metric data and notifies users when trigger thresholds are exceeded. Once created, alertes will be scheduled and executed as per the CRON entry specified at the time of alert creation. The alert is associated with at least one trigger and one notification. The trigger may be associated with more than one notification and notification may be associated with more than one trigger.     

##Getting Started with Alerts
You can access the Alert interface via the link at the top of the Argus interface.      

##Creating an Alert
To create an Alert, click the Alerts tab on the Argus homepage and then click the **add** button. The alert is created with default data under Alert List. To edit default values, click the alert name. 

**CRON Entry** is used by Argus scheduler to schedule the alert. It represents the time and frequency of alert evaluation.     

**Expression** is used to retrieve the metric data in order to evaluate the triggering conditions. 