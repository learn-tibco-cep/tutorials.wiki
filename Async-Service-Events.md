The [Async Service](https://github.com/learn-tibco-cep/tutorials/wiki/State-Machine-for-Async-Service) handler subscribes 2 event types (client-request and service-response) and publishes 2 event types (service-request and client-response).  This page describes the design of these events and practical tips when they are carried on FTL channel destinations.

## ClientRequest
This event is published by a client application.  When the `Async Service` receives an event of this type, it starts the lifecycle of a new service handler.

The event contains the following properties.
|Name|Type|Description|
|---|---|---|
|message|String|Content of the request|
|requestTime|long|Timestamp when the event is created by a client|

For more complex request, it may be better to use an event `payload` to carry an XML or JSON document (see `Tips` section below for more details).  This tutorial uses only a simple `message` property.

### Default destination
This event defines its default destination as `clientRequest` on [FTLClient channel](https://github.com/learn-tibco-cep/AsyncService/blob/main/Channels/FTLClient.channel).  It is not absolutely required for the service itself, but it helps event publishers such as a [Test Driver](https://github.com/learn-tibco-cep/tutorials/wiki/State-Machine-for-Async-Service#test-driver) to route the event to its most common destination.

### Preprocessor function
The function [onClientRequest](https://github.com/learn-tibco-cep/AsyncService/blob/main/RuleFunctions/Preprocessors/onClientRequest.rulefunction) is assigned as the preprocessor function of the destination `clientRequest` as shown in the [Demo.cdd](https://github.com/learn-tibco-cep/AsyncService/blob/main/Demo.cdd).

This function is executed for each event received on this destination.  It will create a new handler to track the progress of the request lifecycle, and send out a [Service Request](#servicerequest) to start the asynchronous process.

## ClientResponse
This event is published by the `Async Service` handler after it has collected all expected service responses, or when the process has timed out.

The event contains the following properties.
|Name|Type|Description|
|---|---|---|
|message|String|Summary message of the response|
|requestTime|long|Timestamp when the corresponding request was created|
|receiptTime|long|Timestamp when the corresponding request was received|
|responseTime|long|Timestamp when the response is created|
|status|String|`Complete` or `Timeout`|

This event will include a `payload` that is a JSON document containing multiple service responses (see `Tips` section below for more details about event payload).

The function [sendClientResponse](https://github.com/learn-tibco-cep/AsyncService/blob/main/RuleFunctions/sendClientResponse.rulefunction) is implemented to create the JSON payload and to publish the event to its default destination.  Note that the JSON payload is constructed by simple string manipulation in this tutorial, while more complex JSON document should consider more bulletproof ways for JSON object serialization. 

### Default destination
This event defines its default destination as `clientResponse` on [FTLClient channel](https://github.com/learn-tibco-cep/AsyncService/blob/main/Channels/FTLClient.channel).  Thus events of this type will be routed to this destination unless specified otherwise.

### Preprocessor function
The consumer of this event type, e.g., [Test Driver](https://github.com/learn-tibco-cep/tutorials/wiki/State-Machine-for-Async-Service#test-driver), assigns a preprocessor function [onClientResponse](https://github.com/learn-tibco-cep/AsyncService/blob/main/TestDriver/onClientResponse.rulefunction) to the destination `clientResponse` as shown in the [Demo.cdd](https://github.com/learn-tibco-cep/AsyncService/blob/main/Demo.cdd).

This function is executed for each event received on this destination.  The `Test Driver` uses this function to aggregate performance statistics of the end-to-end process.

## ServiceRequest
This event is published by the `Async Service` handler to start a new process after it receives a client request.  The event is supposed to be processed by one or more service providers that can gather relevant business data and return them back to the `Async Service` handler.

The event contains the following properties.
|Name|Type|Description|
|---|---|---|
|correlationId|String|The unique ID of the service handler that service provider should send back with service responses|
|message|String|Content of the request|
|requestTime|long|Timestamp when the request is created|
|expectedResponses|long|Number of expected service responses|

This event will include a `payload` that is a JSON document containing multiple service responses (see `Tips` section below for more details about event payload).

The function [sendClientResponse](https://github.com/learn-tibco-cep/AsyncService/blob/main/RuleFunctions/sendClientResponse.rulefunction) is implemented to create the JSON payload and to publish the event to its default destination.  Note that the JSON payload is constructed by simple string manipulation in this tutorial, while more complex JSON document should consider more bulletproof ways for JSON object serialization. 

### Default destination
This event defines its default destination as `clientResponse` on [FTLClient channel](https://github.com/learn-tibco-cep/AsyncService/blob/main/Channels/FTLClient.channel).  Thus events of this type will be routed to this destination unless specified otherwise.

### Preprocessor function
The consumer of this event type, e.g., [Test Driver](https://github.com/learn-tibco-cep/tutorials/wiki/State-Machine-for-Async-Service#test-driver), assigns a preprocessor function [onClientResponse](https://github.com/learn-tibco-cep/AsyncService/blob/main/TestDriver/onClientResponse.rulefunction) to the destination `clientResponse` as shown in the [Demo.cdd](https://github.com/learn-tibco-cep/AsyncService/blob/main/Demo.cdd).

This function is executed for each event received on this destination.  The `Test Driver` uses this function to aggregate performance statistics of the end-to-end process.

## ServiceResponse

## Tips on FTL Destinations