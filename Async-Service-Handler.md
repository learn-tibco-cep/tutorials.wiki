This page describes the design of the Async Service handler and its state machine diagram, which controls the lifecycle of a client request.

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

<img width="498" alt="statemachine" src="https://user-images.githubusercontent.com/6663438/210157743-c36757fa-bd7c-44cc-8f0b-df2334704575.png">

It specifies the following flow of rules for managing the lifecycle of a client request.

|Transition/State|Condition|Action|
|---|---|---|
|in `Pending` state|timeout of max wait|/RuleFunctions/handleServiceTimeout|
|self transition to `Pending` state|received a ServiceResponse|/RuleFunctions/handleServiceResponse|
|transition out of `Pending` state|received all ServiceResponses|/RuleFunctions/sendClientResponse|
|enter `End` state| |/RuleFunctions/updateStats & cleanup|

## Tips
Following practical tips may be helpful when developing BE applications using the State Machine.

### State timeout
The state timeout rule, as used on the `Pending` state of this tutorial, is the most attractive feature of a state machine diagram.  It is the simplest and most visual way to implement any time-boxed activities.  It is also the only feature that does not have a straight-forward alternative implementation by using only plain rules and functions.

### Keep complex code out of state machine
It is the best to keep the state machine diagram clean by extracting implementation details into rule-functions that can be edited outside of the state-machine editor.  For example, all actions in the state machine of this tutorial are simple calls to a rule-function.  Thus, most update during the development would not require opening and editing the state machine diagram.

### Frozen BE studio UI
It happens more frequently on MacOS.  Due to thread deadlocks between SWT and AWT in Eclipse UI, the BE studio UI may become not responsive when you try to open a state machine diagram or other artifacts.

I found that the chance of studio freeze is reduced if you always open the associated concept editor but close other editors before you open a state machine diagram.

If the studio UI freezes, however, you have to `force quit` the studio, and re-open it.  In case that it freezes on re-open, you may try to start the studio with a `-clearPersistedState` flag, e.g.,

```
cd $BE_HOME/studio/eclipse/studio.app/Contents/MacOS
./studio -clearPersistedState
```

In the worst case scenario, you may have to re-start the studio using a new empty workspace, and then import your project into the new workspace.