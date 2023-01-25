Most applications in production will require data grid cache and/or persistent data store.  One of the great benefits of the BE platform is that it manages the data cache and persistence transparently.  The platform supports various kind of data grid and database systems for cache and data persistence.  The Apache Ignite is one of the supported options.

This page describes how the `Async Service` can be configured to run with an Ignite distributed cache.  All configurations for the Ignite cache is specified in a CDD file, [DemoCache.cdd](https://github.com/learn-tibco-cep/AsyncService/blob/main/DemoCache.cdd).

## CDD configuration for Ignite cache
Following are configurations in the CDD to support performance testing with Ignite distributed cache.

* In `Cluster Configuration`, choose `Clustered` management mode, and use `Apache Ignite` as the Cluster Provider.
* In `Agent Class Configuration` for the inference class, set `Thread Count` of shared queue appropriately based on the performance requirement.  This value specifies the number of threads used to process inbound messages.  The default value is `10`.  For the performance test of this tutorial, it is set to `64`.
* In `Agent Class Configuration` for the inference class, set the post RTC threads appropriately based on the performance of the network and cache nodes.  The value is set by the property `Agent.inference-class.threadcount`, where `inference-class` is the name of the agent class.  The default value is `2`.  For the performance test of this tutorial, it is set to `10`.
* In `Processing Units Configuration`, set global variables to use cluster locks, e.g., `Agent/LockLocal = false`, and to use `shared` FTL endpoints for inbound messages.

## Required code update
The source code of this tutorial already supports both unclustered in-memory mode and clustered Ignite cache mode.  The only API difference is for the data loading operation.  When running in memory-only mode, it calls `Instance.getByExtIdByUri()`.  When running in cache mode, this API is switched to `Cluster.DataGrid.CacheLoadConceptByExtIdByUri()`.  Both are supported by this tutorial as shown in the function [onHandlerExit](https://github.com/learn-tibco-cep/AsyncService/blob/main/RuleFunctions/Preprocessors/onHandlerExit.rulefunction).

## Build and execute performance test

Clone [source project](https://github.com/learn-tibco-cep/AsyncService), and import it into BE studio workspace, `$WS`, as a `Existing TIBCO BE Studio Project`.  Build the enterprise archive, e.g., `$WS/Demo.ear`.

### Start Ignite cache engines

```
$BE_HOME/bin/be-engine --propFile $BE_HOME/bin/be-engine.tra -n cache-1 -u cache -c ${WS}/AsyncService/DemoCache.cdd Demo.ear
```

Optionally, start more cache engines for load distribution:

```
$BE_HOME/bin/be-engine --propFile $BE_HOME/bin/be-engine.tra -n cache-2 -u cache -c ${WS}/AsyncService/DemoCache.cdd Demo.ear
```

### Start inference engines

```
$BE_HOME/bin/be-engine --propFile $BE_HOME/bin/be-engine.tra -n default-1 -u default -c ${WS}/AsyncService/DemoCache.cdd Demo.ear
```

Optionally, start more inference engines for load distribution:

```
$BE_HOME/bin/be-engine --propFile $BE_HOME/bin/be-engine.tra -n default-2 -u default -c ${WS}/AsyncService/DemoCache.cdd Demo.ear
```

### Start mock service

```
$BE_HOME/bin/be-engine --propFile $BE_HOME/bin/be-engine.tra -n mock -u mock -c ${WS}/AsyncService/DemoCache.cdd Demo.ear
```

### Start test driver

```
$BE_HOME/bin/be-engine --propFile $BE_HOME/bin/be-engine.tra -n test -u test -c ${WS}/AsyncService/DemoCache.cdd Demo.ear
```

As described in [README](https://github.com/learn-tibco-cep/AsyncService/blob/main/README.md), you may adjust the request rate of the test driver by setting the variables of `Test/RequestInterval` and `Test/Publishers`.

