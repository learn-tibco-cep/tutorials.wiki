The tutorials do not assume previous knowledge of the TIBCO CEP platform, although experiences of any programming language and rule-based systems would be a plus.

However, you must be a customer of [TIBCO](https://www.tibco.com/) and have access to the following TIBCO products:
* [TIBCO BusinessEvents&reg;](https://www.tibco.com/products/tibco-businessevents)
* [TIBCO FTL&reg;](https://www.tibco.com/products/tibco-ftl)
* [TIBCO ActiveSpaces&reg;](https://www.tibco.com/products/tibco-activespaces)

## Install TIBCO FTL
The tutorials use the TIBCO FTL for high-speed and reliable message exchanges between BE application instances.  Thus, you must first follow the [TIBCO FTL Installation Guide](https://docs.tibco.com/pub/ftl/6.9.1/doc/pdf/TIB_ftl_6.9.1_installation.pdf) to install the product.

You can then start a FTL server as follows if you are on Linux or MacOS:
```
export TIBFTL_ROOT=/opt/tibco/ftl/6.9
$TIBFTL_ROOT/samples/scripts/ftlstart ftls1@localhost:8585
```
To verify the installation of TIBCO FTL, you can start a message subscriber:
```
$TIBFTL_ROOT/samples/bin/tibftlrecv localhost:8585
```
Then open another terminal to publish a message:
```
$TIBFTL_ROOT/samples/bin/tibftlsend localhost:8585
```
The subscriber terminal should display a received message that indicates a successful installation of the TIBCO FTL:
```
Received message
  {string:type="hello", string:message="hello world earth"}
```

&nbsp;

**Next Step:** [Get Started](https://github.com/learn-tibco-cep/tutorials/wiki/Get-Started)