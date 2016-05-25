[User Guide](User Guide)
***

Metric query grammar includes a wide variety of utility transforms. These transforms can take as their input time series data, either as the result of a metric query or of another transform. Transforms may also require constants as parameters. Constant values are specified by a ‘$’ prefix.

In the syntax examples in this reference, the <time_series> token represents the result of either a <time_series> or a <transform>. All metric queries and transforms are multiple input multiple output, however they may return one or more time series in the result set, depending on the behaviour of specific transforms.

#Transforms

|Transforms     | Description    |
|---|---|
|[ABOVE](#above)|Culls all input metrics whose set of data point values, when evaluated, are not above the numerical limit.|
|[ABSOLUTE](#absolute)|Converts the data point values to their corresponding absolute value.|
|[ALIAS](#alias)    | Transforms the name one or more metrics. |
|[AVERAGE](#average)   |Calculates the average of all values at each timestamp.   |
|[BELOW](#below)    |Culls all input metrics whose set of data point values are not below the numerical limit. |
|[CONSECUTIVE](#consecutive)|Returns all data points that are consecutive.|
|[COUNT](#count)|Calculates a metric having a set of timestamps.|
|[CULL_ABOVE](#cull_above)  |Removes data points from metrics if the value is above a limit.|
|[CULL_BELOW](#cull_below)  |Removes data points from metrics id the value is below a limit  |
|[DERIVATIVE](#derivative)|Calculates the discrete time derivative. |
|[DEVIATION](#deviation)|Calculates the standard deviation per timestamp for a collection of input series, or the standard deviation for all data points for a single input series.|
|[DIFF](#diff)|Calculates an arithmetic difference.| 
|[DIFF_V](#diff_v)|Calculates and arithmetic difference using a vector of subtrahends to be subtracted from each input time series.|
|[DIVIDE](#divide)|Calculates a quotient.| 
|[DIVIDE_V](#divide_v) |Calculates a quotient using a vector of divisors to be divided into each time series. |
|[DOWNSAMPLE](#downsample) |Down samples one or more metrics.|
|[EXCLUDE](#exclude) |Culls metrics based on the matching of regular expression against the metric identifier.| 
|[FILL](#fill) | Creates additional data points to fill gaps.|
|[FILL_CALCULATE](#fill_calculate)| Creates constant line based on the calculated value.|
|[GROUP](#group)|Calculates the union of all data points of time series that match the regular exception. Also, having the time periods that calculate overlap as the intersection of the time series. |
|[HIGHEST](#highest)| Evaluates all input metrics based on an evaluation of the metric data point values, returning top metrics having the highest evaluated value.|
|[INCLUDE](#include)| Retains metrics based on the matching of a regular expression against the metrics identifier.|
|[INTEGRAL](#integral)| Calculates the discrete time integral.|
|[JOIN](#join)| Joins multiple lists of metrics into a single list. |
|[LIMIT](#limit) | Returns a subset input metics in stable order from the head of the list not to exceed the specified limit. |
|[LOG](#log) |Calculates the logarithm according to the specified base.|
|[LOWEST](#lowest)|Evaluates all input metrics based on an evaluation of the metric data point values, returning top metics having the lowest evaluated value.|
|[MAX](#max)|For each timestamp in the input range, calculate the maximum value across all input metrics. |
|[MIN](#min)  |For each timestamp in the input range, calculate the minimum value across all input metrics.|
|[MOVING](#moving)| Evaluates input metrics using a moving window. |
|[NORMALIZE](#normalize)| Normalizes the data point values of time series.|
|[NORMALIZE_V](#normalize_v)| Normalizes the data point value of time series using a vector of unit normals to be applied to each input time series.|
|[PERCENTILE](#percentile)| Calculates the Nth percentile.|
|[PROPAGATE](#propagate)|Forward fills gaps with the last known value at the start(earliest occurring time) of the gap. |
|[RANGE](#range)| Calculates the difference between the maximum and minimum values at each timestamp.|
|[SCALE](#scale)| Calculates a product.|
|[SCALE_V](#scale_v)| Calculates a product using a vector of multipliers to be multiplied into each input time series.|
|[SHIFT](#shift)|Shifts the timestamp for each data point by the specified constant. |
|[SORT](#sort)|Sorts a list of metrics.|
|[SUM](#sum)|Calculates an arithmetic sum.|
|[SUM_V](#sum_v)|Calculates an arithmetic sum using a vector of addends to be summed with each input time series.|
|[UNION](#union)| Perform the union of all data points for the given time series.|


##ABOVE
Culls all input metrics whose set of data point values, when evaluated, are not above the numerical limit. Type indicates the type of evaluation to perform. Must be one of 'avg', 'min', 'max', 'recent'. All evaluation types consider all data points for a metric with the exception of 'recent' which only evaluates the most recent data point in the series. If the type is not specified, ‘avg’ is used.

```java
ABOVE(<time_series>[,<time_series>]*,<limit>,<type>)
ABOVE(<time_series>[,<time_series>]*,<limit>)
```

#####`Example 1: ABOVE(-1d:scope:metric:avg:4h-avg, $0.5, $avg)`
```javascript
Input:
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "0",
    "1444392000000": "0",
    "1444406400000": "0",
    "1444420800000": "0",
    "1444435200000": "0",
    "1444449600000": "0"
  }
}

Output:
[]
```

##### `Example 2: ABOVE(-1d:scope:metric:avg:4h-avg, $0.5)`
```javascript
Input:
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "1",
    "1444392000000": "1",
    "1444406400000": "1",
    "1444420800000": "1",
    "1444435200000": "1",
    "1444449600000": "1"
  }
}

Output:
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "1",
    "1444392000000": "1",
    "1444406400000": "1",
    "1444420800000": "1",
    "1444435200000": "1",
    "1444449600000": "1"
  }
}
```

##### `Example 3: ABOVE(-1d:scope:metric:avg:4h-avg, $0.5, $recent)`
```javascript
Input:
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "0",
    "1444392000000": "0",
    "1444406400000": "0",
    "1444420800000": "0",
    "1444435200000": "0",
    "1444449600000": "1"
  }
}

Output:
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "0",
    "1444392000000": "0",
    "1444406400000": "0",
    "1444420800000": "0",
    "1444435200000": "0",
    "1444449600000": "1"
  }
}
```

##ABSOLUTE    
Converts the data point values to their corresponding absolute value.    

```java
ABSOLUTE(<time_series>[,<time_series>]*)
```     

#####`Example 1: ABSOLUTE(-1d:scope:metric:avg:4h-avg)`
```javascript
Input:    
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "109.6666666666666",
    "1444392000000": "114.3333333333334",
    "1444406400000": "-37.5",
    "1444420800000": "-34.5",
    "1444435200000": "-15.5",
    "1444449600000": "1.0"
  }
}


Output:
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "109.6666666666666",
    "1444392000000": "114.3333333333334",
    "1444406400000": "37.5",
    "1444420800000": "34.5",
    "1444435200000": "15.5",
    "1444449600000": "1.0"
  }
}
```


##ALIAS

Transforms the name of one or more metrics.     

```java 
ALIAS(<time_series)[,<time-series>]*)
```
|Input|Output|
|----|----|
|ALIAS(-1d:scope:metric:avg:4h-avg, $new_metric, $literal)|-1d:scope:new_metric:avg:4h-avg (Changes the output metric name to new_metric)|
|ALIAS(-1d:scope:metric:avg:4h-avg, $/metric/new_metric/, $regex)|-1d:scope:new_metric:avg:4h-avg (Replaces “metric” in input metric name with “new_metric” in output metric name)|
|ALIAS(-1d:scope:old_metric:avg:4h-avg, $/old/new/, $regex)|-1d:scope:new_metric:avg:4h-avg (Replaces “old” in input metric name with “new” in output metric name|

##AVERAGE
Calculates the average of all values at each timestamp.

> **Average Example**

```javascript
Input:    
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "1",
    "1444392000000": "1",
    "1444406400000": "1",
    "1444420800000": "1",
    "1444435200000": "1",
    "1444449600000": "1"
  }
}
},{
  "scope": "scope",
  "metric": "metricB",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "2",
    "1444392000000": "2",
    "1444406400000": "2",
    "1444420800000": "2",
    "1444435200000": "2",
    "1444449600000": "2"
  }
}]


Output: 
{
  "scope": "AVERAGE",
  "metric": "metricA",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "1.5",
    "1444392000000": "1.5",
    "1444406400000": "1.5",
    "1444420800000": "1.5",
    "1444435200000": "1.5",
    "1444449600000": "1.5"
  }
```

##BELOW
Culls all input metrics whose set of data point values, when evaluated, are not below the numerical limit. Type indicates the type of evaluation to perform. Must be one of 'avg', 'min', 'max', or 'recent'. All evaluation types consider all data points for metics with the exception of 'recent', which only evaluats the most recent data point in the series. If the type is not specified, 'avg' is used. 

```java
BELOW(<time_series>[,<time_series>]*,<limit>,<type>)     
BELOW(<time_series>[,<time_series>]*,<limit>)
```

#####`Example 1: BELOW(-1d:scope:metric:avg:4h-avg,$0.5,$avg)`
```javascript
Input:
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "0",
    "1444392000000": "0",
    "1444406400000": "0",
    "1444420800000": "0",
    "1444435200000": "0",
    "1444449600000": "0"
  }
}

Output:
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "0",
    "1444392000000": "0",
    "1444406400000": "0",
    "1444420800000": "0",
    "1444435200000": "0",
    "1444449600000": "0"
  }
}
```

#####`Example 2: BELOW(-1d:scope:metric:avg:4h-avg,$0.5)`
```javascript
Input:
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "1",
    "1444392000000": "1",
    "1444406400000": "1",
    "1444420800000": "1",
    "1444435200000": "1",
    "1444449600000": "1"
  }

Output:
[]
```
#####`Example 3: BELOW(-1d:scope:metric:avg:4h-avg,$0.5,recent)`
```javascript
Input:
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "1",
    "1444392000000": "1",
    "1444406400000": "1",
    "1444420800000": "1",
    "1444435200000": "1",
    "1444449600000": "0"
  }
}

Output:
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "1",
    "1444392000000": "1",
    "1444406400000": "1",
    "1444420800000": "1",
    "1444435200000": "1",
    "1444449600000": "0"
  }
}
```


##CONSECUTIVE
Returns all data points that are consecutive. The first interval parameter defines the threshold of consecutivity that you want to collect. Any continuous data points whose connected time window larger than this threshold will be collected. The second internal parameter is the by default data point density on the time series. 

```java
CONSECUTIVE(,time_series>,$interval,$interval)
```

#####`Example: CONSECUTIVE(-1d:scope:metric:avg:4h-avg,$3s,$1s)`

```javascript
Input:
[{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1400000000000": "1",
    "1400000003000": "2",
    "1400000004000": "3",
    "1400000005000": "4",
    "1400000008000": "5",
    "1400000009000": "6"
  }
}]

Output:
[{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1400000003000": "2",
    "1400000004000": "3",
    "1400000005000": "4",
  }
}]
```

##COUNT
Calculates a metric having a set of timestamps that are the union of all input metric timestamp values. Each timestamp value is the constant value of the count of input metrics.

```java
COUNT(<time_series>[,<time_series>]*)
```

#####`Example: COUNT(-2d:-1d:scope:metricA:avg:4h-avg,-1d:scope:metricB:avg:4h-avg)`

```javascript
Input:
[{
  "scope": "scope",
  "metric": "metricA",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "1",
    "1444392000000": "2",
    "1444406400000": "3",
    "1444420800000": "4",
    "1444435200000": "5",
    "1444449600000": "6"
  }
},{
  "scope": "scope",
  "metric": "metricB",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "7",
    "1444392000000": "8",
    "1444406400000": "9",
    "1444420800000": "10",
    "1444435200000": "11",
    "1444449600000": "12"
  }
}]

Output:
{
  "scope": "COUNT",
  "metric": "metricA",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "2",
    "1444392000000": "2",
    "1444406400000": "2",
    "1444420800000": "2",
    "1444435200000": "2",
    "1444449600000": "2"
  }
}
```

##CULL_ABOVE
Removes data points from metrics if their value is above a limit. 

> **NOTE**: Cull above and cull below require two constants: limit and type.

```java
CULL_ABOVE(<time_series>[,<time_series>]*,<limit>)
```

#####`Example: CULL_ABOVE(-2d:-1d:scope:metric:avg:4h-avg,$3)`

```javascript
Input:
{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "1",
    "1444392000000": "2",
    "1444406400000": "3",
    "1444420800000": "4",
    "1444435200000": "5",
    "1444449600000": "6"
  }
}

Output:
{
  "scope": "CULL_ABOVE",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "1",
    "1444392000000": "2",
    "1444406400000": "3",
  }
}
```

##CULL_BELOW
Removes data points from metrics that have their value below a limit. 

```java
CULL_BELOW(<time_series>[,<time_series>]*,<limit>)
```

#####`Example: CULL_BELOW(-2d:-1d:scope:metric:avg:4h-avg,$3)`

```javascript
Input:
[{
  "scope": "scope",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444377600000": "1",
    "1444392000000": "2",
    "1444406400000": "3",
    "1444420800000": "4",
    "1444435200000": "5",
    "1444449600000": "6"
  }
}]

Output:
[{
  "scope": "CULL_BELOW",
  "metric": "metric",
  "tags": {},
  "namespace": null,
  "datapoints": {
    "1444406400000": "3",
    "1444420800000": "4",
    "1444435200000": "5",
    "1444449600000": "6"

  }
}]
```