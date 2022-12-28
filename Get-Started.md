In this tutorial, you will implement and test your first BE application and learn the key concepts of the TIBCO CEP platform.

## Key Concepts of BE Applications
* **Concepts** are structured, and stateful data objects that may be loaded in-memory, or stored in a cache cluster or persistent store;
* **Events** are structured messages inbound from or outbound to a messaging or API service;
* **Connection Resources** are configurations of external connections of messaging servers or API services of a supported protocol;
* **Event Destinations** are definitions of messaging queues/topics or API endpoints that are typically associated with specified event types;
* **Rule Functions** can be coded to perform preprocessing actions for events of specified types;
* **Rules** implement business logic for creating or updating concepts and events under specified conditions;
* **EAR File** is the deployable package of a BE application including the runtime components of an event processing agent;
* **CDD File** is the runtime configuration for cluster instances and persistent storages of event processing agents.

## Business Scenario
This tutorial introduces a very simple, but also very common event processing scenario:
* **Event-driven Action**: When a FTL message is received, it checks if a `Clock` object specified by the message exists already, and if so, it resets the `Clock`, otherwise, it creates a new Clock;
* **No-event Action**: If no FTL message is received for a clock, it increases the clock tick every 10 seconds.  This demonstrates a common business use-case of missed events that are expected within a specified time window.

## Prerequisites
This tutorial receives inbound events from the `default` endpoint of a FTL server.  Thus, you must install `TIBCO FTL` as described in [Prerequisites](https://github.com/learn-tibco-cep/tutorials/wiki/Prerequisites).

## Tutorial Instructions
The following video leads you through the steps to build the application:

[![Build BE application in 10 minutes](https://markdown-videos.deta.dev/youtube/W-f-tsBBY4A)](https://youtu.be/W-f-tsBBY4A)

The following video shows the steps to configure and run the application:

[![BE Get Started 2](https://markdown-videos.deta.dev/youtube/yqOS3Sr4rWg)](https://youtu.be/yqOS3Sr4rWg)

## Source Code
The complete BE project built by this tutorial can be downloaded from [Demo](https://github.com/learn-tibco-cep/Demo).

You may clone the `Demo` repository, and import it into your BE studio workspace as a `Existing TIBCO BE Studio Project`.

&nbsp;

**Next Step:** [State Machine for Async Service](https://github.com/learn-tibco-cep/tutorials/wiki/State-Machine-for-Async-Service)