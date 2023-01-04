The [Async Service](https://github.com/learn-tibco-cep/tutorials/wiki/State-Machine-for-Async-Service) tutorial includes a multi-threaded client simulator used to support performance testing.  It is implemented in the project folder [TestDriver](https://github.com/learn-tibco-cep/AsyncService/tree/main/TestDriver).  This page describes the implementation of the `Test Driver`.

## Engine Startup
As specified in the [Demo.cdd](https://github.com/learn-tibco-cep/AsyncService/blob/main/Demo.cdd), when the `Test Driver` agent starts, it calls the [startup](https://github.com/learn-tibco-cep/AsyncService/blob/main/TestDriver/startup.rulefunction) function, which schedules a number of randomly delayed timer events, and so multiple request publishers can kick off later at a different time.

It also calls the [initializeStats](https://github.com/learn-tibco-cep/AsyncService/blob/main/Stats/initializeStats.rulefunction) function to start the [Performance Stats Collector](https://github.com/learn-tibco-cep/tutorials/wiki/Stats-Collector).

## Delayed Dispatcher
Each timer event scheduled at the engine startup will trigger the [DelayedDispatch](https://github.com/learn-tibco-cep/AsyncService/blob/main/TestDriver/DelayedDispatch.rule) rule, which will send a `Dispatch` event to start a request publisher on a separate engine thread.

## Client Request Publisher
When a `Dispatch` event is sent to its default destination on a [Local channel](https://github.com/learn-tibco-cep/AsyncService/blob/main/TestDriver/Local.channel), it executes the preprocessor function [publishClientRequests](https://github.com/learn-tibco-cep/AsyncService/blob/main/TestDriver/publishClientRequests.rulefunction) as configured in `Demo.cdd` for the local event destination.

The preprocessor function will then continue to publish client requests at a pre-configured event rate, which drives the performance testing of the `Async Service` handler.

## Client Response Handler
The `Demo.cdd` also specifies a preprocessor function for the FTL destination of `Client Response` messages.  The preprocessor function [onClientResponse](https://github.com/learn-tibco-cep/AsyncService/blob/main/TestDriver/onClientResponse.rulefunction) will update the performance statistics and print out the stats periodically.

## Engine configuration

## Tips

* Use timer events to schedule delayed tasks.  At the startup of the test driver, the function [startup](./TestDriver/startup.rulefunction) schedules multiple request message publishers at random delays, so each publisher will start at a different time.  The delayed timer event will trigger the rule [DelayedDispatch](./TestDriver/DelayedDispatch.rule).
* Use local channel to spawn multiple threads.  Instead of starting message publishers in the `DelayedDispatch` rule, which would execute in the single timer thread, the `DelayedDispatch` rule sends a `dispatch` event to a local channel destination, which will be processed by the preprocessor function [publishClientRequests](./TestDriver/publishClientRequests.rulefunction) on a different thread.  This is a common technique to spawn multiple concurrent threads since BE does not allow you to create threads explicitly.

The test driver also implements a preprocessor function [onClientResponse](./TestDriver/onClientResponse.rulefunction) that subscribes response messsages and collects and prints out performance statistics.

The test driver is configured using the following `global variables`, whose default values are overridden by properties of the `test` PU in [Demo.cdd](./Demo.cdd).

|Variable Name|Description|Default|
|---|---|---|
|Test/Publishers|Number of concurrent publisher threads|3|
|Test/RequestCount|Number of requests to send per thread|1001|
|Test/RequestInterval|ms to sleep between consecutive requests|20|
|Test/PrintStats|Print stats after receiving this number of responses|200|