The [Async Service](https://github.com/learn-tibco-cep/tutorials/wiki/State-Machine-for-Async-Service) handler interacts with clients and external service providers by using 4 FTL endpoints, which are configured as BE channel destinations.  This page describes the specifications of the FTL channel destinations.

## FTL Connection and Channels
[FTL Connection](https://github.com/learn-tibco-cep/AsyncService/blob/main/SharedResources/FTL.ftl) is defined as a BE shared resource.  The server URL is a global variable `FTL/Server_URL`, which can be set at deployment time.

[Client Channel](https://github.com/learn-tibco-cep/AsyncService/blob/main/Channels/FTLClient.channel) is defined to hold client request and response endpoints.

[Service Channel](https://github.com/learn-tibco-cep/AsyncService/blob/main/Channels/FTLService.channel) is defined to hold service request and response endpoints.

Both channels share the same FTL connection.  At runtime, the BE engine will connect to all 4 FTL endpoints, and thus it does not make much difference to define 2 FTL channels, or simply define a single FTL channel that holds all 4 FTL destination.

However, grouping FTL endpoints into multiple channels gives you more flexibility to disable some channels in a BE engine, and thus remove the dependency of the engine on some FTL endpoints.  For example, the [Mock Service](https://github.com/learn-tibco-cep/tutorials/wiki/State-Machine-for-Async-Service#mock-service) can be configured to disable the `Client Channel` since it is a service provider that depends on only the endpoints for service request and response.  Refer the `Tips` section below for how to disable a channel.

## Client Channel
This channel specifies FTL endpoints for client request and response messages.  Both messages are sent to a `shared` endpoint of the `default` FTL application, which means that when multiple consumers are running, each message will be sent to only one of the consumers with the same `durable name`.

### Client Request
This FTL endpoint is defined for a client, e.g., a `TestDriver`, to send `ClientRequest` messages to one or more `Async Service` handlers.  It is configured as follows.

|Property|Value|Comments|
|---|---|---|
|Name|clientRequest|Name of the channel destination|
|Default Event|/Events/ClientRequest|Deserialize FTL message to this type if event type is not specified|
|Application Name|default|FTL application name. `default` is pre-configured by FTL installation.|
|Endpoint Name|shared|FTL endpoint.  `shared` is pre-configured by FTL for behavior of messaging queues.|
|Instance Name|default|FTL application instance.  `default` is pre-configured by FTL installation.|
|Format Name|ClientRequest|FTL message format. FTL recognize dynamic format, so it is not necessary to configure it in FTL.|
|Content Matcher|`{"_nm_": "ClientRequest"}`|FTL message content filter. It receives only messages of specified BE event type.|
|Durable Name|ClientRequest|FTL durable name. Must be specify the same name for load-balancing consumers of the same type.|

## Service Channel

## Tips

### Use default FTL application instance for BE application development and testing

### Choose a thread model for an inbound channel destination

### Configure shared queue for an agent class
setting queue size and thread count for `Shared Queue` in the `Agent Class` configuration

### Disable channels for an agent class