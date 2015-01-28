This page explains the different maven projects.

# 1. jcpp.native

The native layer abstracts all OS calls and provides a uniform API to all the above layers.
In all above layers, there should be no use of macros calls based on OS type.
All API provided by this layer starts to look like Java API.



##### a. _jcpp.native.include_

The API provided by the native layer. The API provides a homogenous way to access OS functionnalities like File manipulation, Socket read/accept, Threading, Process forking, Library loading, ...


##### b. _jcpp.native.windows_

The windows implementation of the native API. Mainly all the API are extended and the implementation uses native windows calls.

##### c. _jcpp.native.unix_

The unix implementation of the native API. Mainly all the API are extended and the implementation uses native unix calls.

##### d. _jcpp.native.api_

This project is used as an entry point to the native layer.



# 2. jcpp.core

This layer contains basic blocks that have equivalents in Java.



##### a. _jcpp.core.lang_

This project is the main project. It contains all root objects like JObject, JPackage and define essential Java packages with their main functionnalities, like jcpp.io, jcpp.lang, jcpp.net, jcpp.nio, jcpp.security, jcpp.util.


##### b. _jcpp.core.gc_

This project is the implementation of the Garbage Collector. It needs wiki space by itself :)
Basically it uses C++ native libraries (vector, delete, ...) and doesn't depend on other jcpp projects.


##### c. _jcpp.core.java-tests_

Contains java tests that will serialize different type of objects and marshal them into files so that C++ tests unmarshal them and test that Object serialization is working.

##### d. _jcpp.core.tests_

Contains C++ tests that cover lang project. These tests will use produced files by java-tests project and unmarshal the objects and assert them to the expected reference.
For the time being a run script assembles all dependencies and run the tests. The tests are written using junit project ...

##### e. _jcpp.core.java-rmi_

This project contains the Java version of a RMI module.

##### f. _jcpp.core.java-rmi-tests_

This project is used to test interoperability between C++ and Java.

##### g. _jcpp.core.rmi_

This project contains the C++ version of a RMI module.

##### h. _jcpp.core.rmi-tests_

This project is used to test interoperability between C++ and Java.

##### i. _jcpp.core.util-concurrent_

This project contains the C++ version java.util.concurrent

##### j. _jcpp.core.java-util-concurrent-tests_

Like previous test projects, this project's aims is to marshal Java objects that will be unmarshalled by C++ test project.

##### k. _jcpp.core.util-concurrent-tests_

This project contains tests of util-concurrent project and uses previous project output in order to test the unmarshalling.

##### l. _jcpp.core.jcpp-exe_

Among all JCPP C++ projects, this project is the only project that produces an executable. All C++ projects produces libraries. The only main works like 'java' executable : loading classes using classloaders, loading the class given its name, finding the static method main and invoking it using the provided arguments from the command line.

It is quite powerful as it allows us to have only one executable. 

The project uses jcpp::cli in order to parse the command line arguments.


# 3. jcpp.junit

As one can guess, the implementation of java junit framework. As annotations are not completely implemented yet, the framework works by extending classes. 

All C++ unit tests developed in JCPP are using it !

# 4. jcpp.cli

Implementation of java apache project [CLI](http://commons.apache.org/proper/commons-cli/). It is used in jcpp.core.jcpp-exe to parse arguments passed from the native command line.

# 5. jcpp.xml

Contains projects related to XML functionnalities.

##### a. _jcpp.xml.jaxp_

Project that defines basic SAX and DOM APIs and a very simple implementation.

##### b. _jcpp.xml.jaxp-tests_

Very basic tests of the previous project.


# 6. jcpp.build

##### a. _jcpp.build.pre.mavenplugin_

Plugins used while compiling JCPP code source. 

There should be a detailed documentation explaining what it basically does: parses the include/sources to remove macros, generates reflection code, handles garbage collection ...

# 7. jcpp.tools

##### a. _jcpp.tools.parser_

Parses C++ code using CDT and gives an easy API. This project is used by the maven plugins.

##### b. _jcpp.tools.converter_

The dream :) 

Translates Java code giving its source code and its class files into C++ code using JCPP APIs. 

For the moment very basic and not very far to cover 80% of the generation shortly.
