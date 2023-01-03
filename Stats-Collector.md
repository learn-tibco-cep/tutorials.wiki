TIBCO BusinessEvents&reg; provides a few ways to collect application performance stats:
* Performance Profiler as described in [Developers Guide](https://docs.tibco.com/pub/businessevents-enterprise/6.2.2/doc/pdf/TIB_businessevents-enterprise_6.2.2_developers-guide.pdf).  The profiler can be turned on/off by using JMX client (e.g., [VisualVM](https://visualvm.github.io/plugins.html)), TIBCO Hawk, or BE functions.
* In-memory Performance Statistics as described in appendix of [Architects Guide](https://docs.tibco.com/pub/businessevents-enterprise/6.2.2/doc/pdf/TIB_businessevents-enterprise_6.2.2_architects-guide.pdf).  The statistics are collected in JMX MBeans and thus can be viewed by using JMX client such as `VisualVM`.
* OpenTelemetry Data as described in `Architects Guide`.  Telemetry can be configured in a CDD file, and the data can be collected and viewed by using tools such as Jaeger or Premetheus, etc.

We'll discuss these features in separate tutorials.

The [Async Service](https://github.com/learn-tibco-cep/tutorials/wiki/State-Machine-for-Async-Service) tutorial includes a utility for aggregating and printing out performance statistics of detailed process steps.  This utility is implemented by using standard BE catalog functions, and included in the project folder [Stats](https://github.com/learn-tibco-cep/AsyncService/tree/main/Stats).

## Stats Collector Functions
The stats utility can be called by using the following interface functions:

|Name|Description|
|---|---|
|[initializeStats](https://github.com/learn-tibco-cep/AsyncService/blob/main/Stats/initializeStats.rulefunction)|Configure constants, and create empty stats collection|
|[addStat](https://github.com/learn-tibco-cep/AsyncService/blob/main/Stats/addStat.rulefunction)|Add a value, e.g., elapsed time, to a specified stat name|
|[removeStat](https://github.com/learn-tibco-cep/AsyncService/blob/main/Stats/removeStat.rulefunction)|Remove a named stat from the collection, so it is reset|
|[getStatCount](https://github.com/learn-tibco-cep/AsyncService/blob/main/Stats/getStatCount.rulefunction)|Return the count of values in a named stat|
|[printStats](https://github.com/learn-tibco-cep/AsyncService/blob/main/Stats/printStats.rulefunction)|Print out all stats in the collection|

## Examples
In this tutorial, the `Async Service` handler uses this utility to collect stats on elapsed time of client and service requests, as well as number of service responses per client request.

First, `initializeStats` is called at engine startup as configured in the `Demo.cdd`.

Then, at the end of life of each handler, it calls [updateStats](https://github.com/learn-tibco-cep/AsyncService/blob/main/RuleFunctions/updateStats.rulefunction) function to perform the following tasks:
* Use `addStat` to collect performance stats of the handler;
* Use `printStats` to print out all stats periodically based on the value counts.

Following is a sample output of the stats collector:
```
[Stats.printStats] [inference-class] [ServiceElapsed] count: 9042, avg: 0.088, max: 4.000, min: 0.000
[Stats.printStats] [inference-class] [ServiceEnd2End] count: 9042, avg: 1.404, max: 39.000, min: 0.000
[Stats.printStats] [inference-class] [Complete-HandleElapsed] count: 2982, avg: 1.634, max: 41.000, min: 0.000
[Stats.printStats] [inference-class] [Complete-ExpectedResponses] count: 2982, avg: 3.027, max: 5.000, min: 1.000
[Stats.printStats] [inference-class] [Timeout-ExpectedResponses] count: 18, avg: 3.389, max: 5.000, min: 1.000
[Stats.printStats] [inference-class] [Timeout-HandleElapsed] count: 18, avg: 5009.000, max: 5042.000, min: 5002.000
```

This sample output includes 6 stats.  For example, the stat name `Complete-HandleElapsed` and `Complete-ExpectedResponses` present that of the 2982 completed client requests, the handler processing time was `1.634 ms` on average, and each client request received average of `3.027` service responses.

## Tips
Following practical tips may be helpful in BE applications.

### Use `Scorecard` to hold constants
The BE Scorecard is an in-memory data structure that can contain mutable but less volatile set of data.  The stats collector uses a Scorecard [Config](https://github.com/learn-tibco-cep/AsyncService/blob/main/Stats/Config.scorecard) to hold constant literals used by multiple functions, which avoids the bad coding style of replicating same literals in multiple places.

### Use `Concurrent Map` to create thread-safe in-memory data store
BE supports concurrent hash map in a set of standard catalog functions in `Collections.Map.Concurrent`.  Volatile data structure, such as performance stats, must be manipulated with strict thread-safety, which is why the stats collector is implemented on top of concurrent hash maps.

### Use stats collector to print out application performance stats
The stats collector in this tutorial is a general-purpose utility, and it can be used by any BE application without change.  It is often more convenient to print out stats collected by this utility when a process involves asynchronous steps such as the use-case of this tutorial, because other approaches for statistics collection usually will require additional manual computations.  