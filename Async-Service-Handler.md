This page describes the design of the [Async Service](https://github.com/learn-tibco-cep/tutorials/wiki/State-Machine-for-Async-Service) handler and its state machine diagram, which controls the lifecycle of a client request.

## Handler Data Structure
The handler keeps the state of a client request and corresponding service responses, which are required to assemble client responses at the completion of the process.  It defines the following properties.

|Name|Type|Description|
|---|---|---|
|request|String|Client request message|
|requestTime|long|Timestamp when client request was created|
|receiptTime|long|Timestamp when client request was received|
|responseTime|long|Timestamp when client response was published|
|expectedResponses|long|Expected number of service responses to complete the process|
|responses|/Concepts/Response[]|List of received service responses|
|status|String|`Complete` or `Timeout`|

The service responses are stored as `contained concepts` with the following properties.

|Name|Type|Description|
|---|---|---|
|response|String|Service response message|
|requestTime|long|Timestamp when corresponding service request is received by service provider|
|responseTime|long|Timestamp when the service response is published by service provider|
|receiptTime|long|Timestamp when the service response is received by the handler|

The process completes whenever the number of received service responses is equal to the `expectedResponses`.

## Handler State Machine
Following figure is the `Symmetric Layout` of the state machine diagram in BE studio.

![asyncsm](https://user-images.githubusercontent.com/6663438/214430676-b11e73ce-f453-4605-8a12-46e386554df9.png)

It specifies the following flow of rules for managing the lifecycle of a client request.

|Transition/State|Condition|Action|
|---|---|---|
|self transition to `Pending` state|received a ServiceResponse event|/RuleFunctions/handleServiceResponse|
|transition `Pending` to `End`|received all ServiceResponse events|assert event /Events/HandlerExit|
|`Pending` timeout to `End`|timeout of max wait|send event /Events/HandlerExit|

Note that the `Pending` state timeout is not a thread-safe action.  To avoid race conditions, the timeout action sends a `HandlerExit` event to a local channel destination, which will execute a preprocessor function [onHandlerExit](https://github.com/learn-tibco-cep/AsyncService/blob/main/RuleFunctions/Preprocessors/onHandlerExit.rulefunction) that acquires necessary locks for thread-safety.  After the preprocessor keeps it thread-safe, the rule [HandlerDone](https://github.com/learn-tibco-cep/AsyncService/blob/main/Rules/HandlerDone.rule) will perform the required activities, i.e., sending client response, updating stats, and cleaning up the handler.

On the other hand, the normal transition from `Pending` to `End`, after it successfully collected all expected service responses, will not send the `HandlerExit` event to its default destination.  It, instead, calls `assertEvent` to bypass the preprocessor, and execute the HandlerDone` rule directly.  It is safe to do so because the normal state transition was triggered by the last service response event, and the event preprocessor has already acquired a lock to keep the actions thread-safe.

This implementation demonstrates a good practice in BE applications that implements common actions in a rule, and use a preprocessor function as the optional gatekeeper to keep the actions thread-safe.

## Tips
Following practical tips may be helpful when developing BE applications using the State Machine.

### Implement time-boxed activity using state timeout
The state timeout rule, as used by the `Pending` state of this tutorial, is the most attractive feature of a state machine diagram.  It is the simplest and the most visual way to implement time-boxed activities.  It is also the only feature that does not have a straight-forward alternative implementation by using only plain rules and functions, although you can find some options for special use-cases in the next tips.

### State timeout is not thread-safe
Although the state timeout action is often used to cleanup time-boxed activities, it is important to understand that this action is not thread-safe.  It may lead to race conditions when an event is received at the same time that triggers a conflicting state transition.  This tutorial provides a preferred approach to avoid such race conditions when late events may be a concern.  When the `Pending` state times out, it sends a `HandlerExit` event to a local channel destination, which is dispatched to a preprocessor function [onHandlerExit](https://github.com/learn-tibco-cep/AsyncService/blob/main/RuleFunctions/Preprocessors/onHandlerExit.rulefunction) that acquires necessary locks to keep the actions thread-safe.

### State timeout may be processed by any inference engine in a cluster
When BE inference engines are deployed in cluster mode, state timeout actions may be performed by any inference engines in the cluster.  For example, in this tutorial, the mock service is also an inference engine.  When a mock engine is deployed with one or more default inference engines in the same cluster, the mock engine may accidentally pick up a handler timeout, which would be bad because the mock service is not setup to handle such timeout events.  To avoid such failures, we have set the CDD property `be.engine.cluster.scheduler=false` for the mock-service agent class, and so that mock engines will never process any scheduled timers, including the timeouts in state machines.

### Use synchronous functions for time-boxed request-reply activities
BE provides standard catalog functions that can be used to perform synchronous request-and-reply activities that are time-boxed by a specified timeout parameter.

For HTTP protocol, call `HTTP.sendRequest` function, which requires a target HTTP server URL and request configuration that can be constructed by using the function `HTTP.ConnectionInfo.createHTTPConnectionInfo`.

For messaging protocols such as FTL or JMS, call `Event.requestEvent` function, which will send a request to a specified channel destination, and wait for a response event synchronously.

This option is a good alternative to replace state-machine timeout if you expect only a single response for each outbound request.

However, these synchronous calls will block the calling thread, and thus the following good practices should be considered to avoid overall performance issues of the BE engine.
* Make the synchronous function calls in an event preprocessor function, and allocate enough threads to the corresponding channel destination, and thus a slow response will not significantly impact the overall system performance.
* If a synchronous function must be called by a rule, the inference `agent class` for the rule must be configured to use `Concurrent RTC`, so such calls will not block the whole BE engine.
* Do not call synchronous functions from timer-driven rules, i.e., rules that are fired by a timer event (e.g., [DelayedDispatch](https://github.com/learn-tibco-cep/AsyncService/blob/main/TestDriver/DelayedDispatch.rule) in the [Test Driver](https://github.com/learn-tibco-cep/tutorials/wiki/Async-Service-Test-Driver)).  Activities triggered by a timer event should be short because they are all executed sequentially by a single timer thread.  Slow activities such as synchronous function calls to an external service may block the timer thread and result in delayed execution of subsequent timer events.
* Whenever it is possible, you may use a `local channel destination` to dispatch a slow synchronous function call to a preprocessor function on a separate thread (e.g., the above referenced `DelayedDispatch` rule in the `Test Driver` uses this approach).

### Use timer event for time-boxed activities
Timer event can be used to complete or interrupt an on-going activity.  Each timer event may specify a `closure` that identifies the context of a pending task, and thus it is another option to implement time-boxed activities without a state machine.  See the above referenced `Test Driver` for an example of timer event.

However, the sequential execution of timer events is limited to a single BE engine.  For time-boxed activities that span multiple engines, you will have to use the `cluster scheduler` described in the next tip.

### Use cluster scheduler for time-boxed activities that span multiple engines
In a cluster of multiple BE engines, individual steps of a time-boxed activity may be performed by different engines in the cluster.  The time-box behavior of such activities can be implemented by a `cluster scheduler`, or the BE standard catalog function `Cluster.scheduleEvent`.  This feature will be described in a separate tutorial.

### Keep complex code out of state machine
It is the best to keep the state machine diagram clean by extracting implementation details into rule-functions that can be edited outside of the state-machine editor.  For example, all actions in the state machine of this tutorial are simple calls to a rule-function.  Thus, most update during the development would not require opening and editing the state machine diagram.

### Avoid complex state machine
When you implement a use case that has a complex flow of activities, including exception handling such as retry on error, you may intend to use a complex composite of state machines to visually chain the flow of activities together.  **Do not do it!**  

It is a better practice to keep each state machine simple and do only one thing.  For example, the state machine in this tutorial does only one thing, i.e., to collect multiple related responses in a specified time boundary.  Such state machines are functionally simple and stable, and can be viewed as utilities applicable in different application context.  If your complex use case requires data collections from multiple sources, or retry on error, you can use standalone rules to initiate multiple handler instances for different data sources or retries.  A big state machine that hardwires all business logic together is against the fundamental principles of a rule-based system, and it may lead to a maintenance nightmare when business requirements change or the system requires upgrade.

### Frozen BE studio UI
It happens more frequently on MacOS.  Due to thread deadlocks between SWT and AWT in Eclipse UI, the BE studio UI may become not responsive when you try to open a state machine diagram or other artifacts.

I found that the chance of studio freeze is reduced if you always open the associated concept editor but close other editors before you open a state machine diagram.

If the studio UI freezes, however, you have to `force quit` the studio, and re-open it.  In case that it freezes on re-open, you may try to start the studio with a `-clearPersistedState` flag, e.g.,

```
cd $BE_HOME/studio/eclipse/studio.app/Contents/MacOS
./studio -clearPersistedState
```

In the worst case scenario, you may have to re-start the studio using a new empty workspace, and then import your project into the new workspace.