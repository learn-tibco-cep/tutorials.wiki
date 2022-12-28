In this tutorial, we implement an asynchronous service by using a State Machine for the service handler.  Upon receipt of a client request, this service invokes other services, and collects multiple service responses, and then assembles and asynchronously returns a client response by using a FTL message endpoint.

## Key Concepts and Implementation Tips
Besides the fact that asynchronous service is a common CEP application pattern, the implementation of this tutorial introduces the following concepts and practical tips that can be applied to other BE applications.
* **State Machine** is a UML diagram that specifies state transitions of a service handler object.  At runtime, the state machine controls the flow of rule executions triggered by inbound messages or timeout events.
* **FTL Channel Destinations** specify FTL message endpoints used to communicate with clients and other service providers.  This tutorial will cover common practices about using the FTL `pubsub` and `shared` endpoints.
* **Global Variables** are used to define configurable application parameters and their default values.  This tutorial configures these variables by using properties in the CDD file.
* **Scorecards** specify singleton data structures.  This tutorial uses a Scorecard to store a set of constants.
* **Performance Metrics** of a runtime BE engine can be collected by a few different approaches.  This tutorial provides a utility for collecting detailed application stats by using BE rule-functions.
* **Concurrent Map** is a thread-safe Map data structure that can be updated concurrently by multiple threads.  This tutorial uses Concurrent Maps as a thread-safe in-memory store for performance metrics.
* **Test Driver** is often used to simulate client activities in performance testing.  This tutorial demonstrates how such test drivers can be configured as a separate PU in the same BE application project.
* **Mock Service** is often used to simulate external services in system functional testing.  This tutorial demonstrates how a mock service can be easily configured as a separate PU in the same BE application project.

## Prerequisites
This tutorial will not describe the details about how to create individual artifacts from scratch.  Beginner BE developer may refer to the previous tutorial, [Get Started](https://github.com/learn-tibco-cep/tutorials/wiki/Get-Started), to learn about the steps for creating key BE artifacts in BE studio.

## Service Components
List pages for service components here ...

## Mock Service
Describe mock service here ...

## Test Driver
Page for test driver and its configuration goes here ...

## Source Code
The complete BE project described in this tutorial can be downloaded from [AsyncService]().

You may clone the `AsyncService` repository, and import it into your BE studio workspace as a `Existing TIBCO BE Studio Project`.

&nbsp;

**Next Step:** 