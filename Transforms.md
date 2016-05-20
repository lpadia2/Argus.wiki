[User Guide](User Guide)
***

Metric query grammar includes a wide variety of utility transforms. These transforms can take as their input time series data, either as the result of a metric query or of another transform. Transforms may also require constants as parameters. Constant values are specified by a ‘$’ prefix.

In the syntax examples in this reference, the <time_series> token represents the result of either a <time_series> or a <transform>. All metric queries and transforms are multiple input multiple output, however they may return one or more time series in the result set, depending on the behaviour of specific transforms.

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
|[DERIVATIVE](#derivative)| |
|[DEVIATION](#deviation)|Calculates the standard deviation per timestamp for a collection of input series, or the standard deviation for all data points for a single input series.|
|[DIFF](#diff)|Calculates an arithmetic difference.| 
|[DIFF_V](#diff_v)|Calculates and arithmetic difference using a vector of subtrahends to be subtracted from each input time series.|
|[DIVIDE](#divide)|Calculates a quotient.| 
|[DIVIDE_V](#divide_v) |Calculates a quotient using a vector of divisors to be divided into each time series. |
|[DOWNSAMPLE](#downsample) 
|[EXCLUDE](#exclude) 
|[FILL](#fill) 
|[FILL_CALCULATE](#fill_calculate)
|[GROUP](#group)
|[HIGHEST](#highest)
|[INCLUDE](#include)
|[INTEGRAL](#integral)
|[JOIN](#join)
|[LIMIT](#limit) 
|[LOG](#log)
|[LOWEST](#lowest) 
|[MAX](#max)|
|[MIN](#min)  |
|[MOVING](#moving)
|[NORMALIZE](#normalize)
|[NORMALIZE_V](#normalize_v)
|[PERCENTILE](#percentile)
|[PROPAGATE](#propagate)
|[RANGE](#range)|
|[SCALE](#scale)|
|[SORT](#sort)|
|[SUM](#sum)|
|[SUM_V](#sum_v)|
|[UNION](#union)|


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