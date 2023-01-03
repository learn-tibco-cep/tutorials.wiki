TIBCO BusinessEvents&reg; provides a few ways to collect application performance stats:
* Performance Profiler as described in [Developers Guide](https://docs.tibco.com/pub/businessevents-enterprise/6.2.2/doc/pdf/TIB_businessevents-enterprise_6.2.2_developers-guide.pdf).  The profiler can be turned on/off by using JMX client (e.g., [VisualVM](https://visualvm.github.io/plugins.html)), TIBCO Hawk, or BE functions.
* In-memory Performance Statistics as described in appendix of [Architects Guide](https://docs.tibco.com/pub/businessevents-enterprise/6.2.2/doc/pdf/TIB_businessevents-enterprise_6.2.2_architects-guide.pdf).  The statistics are collected in JMX MBeans and thus can be viewed by using JMX client such as `VisualVM`.
* OpenTelemetry Data as described in `Architects Guide`.  Telemetry can be configured in a CDD file, and the data can be collected and viewed by using tools such as Jaeger or Premetheus, etc.

We'll discuss these features in separate tutorials.

This tutorial includes a utility for aggregating and printing out performance statistics of detailed process steps.  This utility is implemented by using standard BE catalog functions, and included in the project folder [Stats](https://github.com/learn-tibco-cep/AsyncService/tree/main/Stats).

## Stats Collector Functions
The stats utility can be called by using the following interface functions:

|Name|Description|
|---|---|
|initializeStats||
|addStat||
|removeStat||
|getStatCount||
|printStats||

## Examples

## Tips
