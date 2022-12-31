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

![State Machine](https://github.com/learn-tibco-cep/AsyncService/tree/main/images/statemachine.png)

It specifies the following flow of rules for managing the process of a client request.

|Transition/State|Condition|Action|
|---|---|---|
|in `Pending` state|timeout of max wait|/RuleFunctions/handleServiceTimeout|
|self transition to `Pending` state|received a ServiceResponse|/RuleFunctions/handleServiceResponse|
|transition out of `Pending` state|received all ServiceResponses|/RuleFunctions/sendClientResponse|
|enter `End` state| |/RuleFunctions/updateStats & cleanup|