[User Guide](User guide)

#Working With Annotations
Annotations are objects associated with a timestamp and, optionally, a time series. Annotations are used for recording an event, which can be used to link a time series to an external event.     

##View Metrics Page
Annotations can be viewed separately via the rest end-point [/annotations](annotation resource) or it can be associated with a time series. Annotations can be automatically added to a time series by an alert notification, when we specify the metrics to annotate field. Whenever a notification is sent an annotation is recorded on the corresponding time series.      

##Annotation Structure
The anatomy of an annotation includes: metric, scope, source, tags, timestamp, type, and user.    

|Annotation Anatomy|Description|
|------------------|-----------|  
|Metric|The metric name associated with the metric.   |  
|Ccope|The scope of the annotation object|     
|Source|Used to describe the data source the annotation was collected from|    
|Tags|Additional information in form of tag key value pair. |      
|Timestamp|The timestamp at which the annotated event occurs.|     
|Type|Describes the category for an annotation|     
|User|The user who is associated with the annotation.  |      

##Publishing Annotations
The process of writing annotation data to Argus is called publishing annotations. Publishing annotations is performed by issuing a POST request to the /collection/annotations web service endpoint with a JSON payload describing the annotation data to be written.     

Annotation data published to Argus is validated immediately, but not committed immediately. The data is enqueued internally and persisted asynchronously using a distributed commit mechanism. The latency of the write endpoint method is in the range of 100 milliseconds. The latency on the commit of annotation data to persistent storage is less than 1 minute. The total time from when an annotation is written to the endpoint to the time it's available in a query result is less than a minute. The exact timing depends on write load and the specific configuration for your Argus deployment.     

> **TIP**: Detailed information about metric publishing can be found in the description of the /collection/annotations endpoint section of the [Web Services section](Web Service API).

######Sample Annotation Payload

```Java
[
 {
  "source":"NA1",
  "scope":"scope",
  "metric":"metric",  
  "id":"someUniqueId",
  "fields": {
   "field1":"value1",
   "user":"user1"
  },
  "tags": {
   "tag1":"tag1"
  },
  "timestamp": 1456350741000,
  "type": "ERELEASE"
 }
]
```

##Querying Annotations
Querying annotations is accomplished via the use of an annotation expression consisting of the time range of interest, scope, metric, and type associated with the annotation.    

######Example: Annotation expression with no user specified
`-4h:scope:metric{tagk=tagv}:type`     

When no user information is specified, the annotation is visible to all users.      


######Example: Annotation expression with user specified information
`-4h:scope:metric{tagk=tagv}:type:user1`     

Your scoped annotations are used to display information specific to a user. So only annotations belonging to “user1” are displayed.    








  
