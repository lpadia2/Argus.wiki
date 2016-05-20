[User Guide](User Guide)
***

Metric query grammar includes a wide variety of utility transforms. These transforms can take as their input time series data, either as the result of a metric query or of another transform. Transforms may also require constants as parameters. Constant values are specified by a ‘$’ prefix.

In the syntax examples in this reference, the <time_series> token represents the result of either a <time_series> or a <transform>. All metric queries and transforms are multiple input multiple output, however they may return one or more time series in the result set, depending on the behaviour of specific transforms.

|     |     |
|---|---|
|[ABOVE](#above)   |        |      | |[RANGE](#range)|
|[ABSOLUTE](#absolute)    |    |  |  |[SCALE](#scale)|
|[ALIAS](#alias)     |    |    |[HIGHEST](#highest)  |[MIN](#min)  |[SCALE_V](#scale_v)|
|[AVERAGE](#average)    |     |[INCLUDE](#include)  |[MOVING](#moving)  |[SHIFT](#shift)|
|[BELOW](#below)     |    |  |[NORMALIZE](#normalize)  |[SORT](#sort)|
|[COUNT](#count)     |    |  |[NORMALIZE_V](#normalize_v)  |[SUM](#sum)|
|[CULL_ABOVE](#cull_above)   |   | |[PERCENTILE](#percentile)  |[SUM_V](#sum_v)|
|[CULL_BELOW](#cull_below)     |    |  |[PROPAGATE](#propagate)  |[UNION](#union)|
|[DERIVATIVE](#derivative)
|[DEVIATION](#deviation)
|[DIFF](#diff) 
|[DIFF_V](#diff_v)
|[DIVIDE](#divide) 
|[DIVIDE_V](#divide_v) 
|[DOWNSAMPLE](#downsample) 
|[EXCLUDE](#exclude) 
|[FILL](#fill) 
|[FILL_CALCULATE](#fill_calculate)
|[GROUP](#group)
|[INTEGRAL](#integral)
|[JOIN](#join)
|[LIMIT](#limit) 
|[LOG](#log)
|[LOWEST](#lowest) 
|[MAX](#max)|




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