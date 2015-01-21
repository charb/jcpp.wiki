This project is the equivalent of Java jaxp. It contains the following important modules:

* the W3C DOM and SAX API
* a very simple implementation of the previous APIs that should be either enhanced or replaced later on

Here is a code sample, exactly like in Java:

```
JDocumentBuilderFactory* factory=JDocumentBuilderFactory::newInstance();
JDocumentBuilder* builder=factory->newDocumentBuilder();
JDocument* document=builder->parse(f);
```