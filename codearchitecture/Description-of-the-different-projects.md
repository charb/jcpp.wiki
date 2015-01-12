This page explains the different maven projects.

# jcpp.native

The native layer abstracts all OS calls and provides a uniform API to all the above layers.
In all above layers, there should be no use of macros calls based on OS type.
All API provided by this layer starts to look like Java API.



##### _jcpp.native.include_

The API provided by the native layer. The API provide a homogenous way to access OS functionnalities like File manipulation, Socket read/accept, Threading, Process forking, Library loading, ...


##### _jcpp.native.windows_

The windows implementation of the native API. Mainly all the API are extended and the implementation uses native windows calls.

##### _jcpp.native.unix_

The unix implementation of the native API. Mainly all the API are extended and the implementation uses native unix calls.

##### _jcpp.native.api_

This project is used as an entry point for the native layer.



# jcpp.core

This layer contains basic blocks that have equivalents in Java.



##### _jcpp.core.lang_

This project is the main project. It contains all root objects like JObject, JPackage and define essential Java packages with their main functionnalities, like jcpp.io, jcpp.lang, jcpp.net, jcpp.nio, jcpp.security, jcpp.util.


##### _jcpp.core.gc_

This project is the implementation of the Garbage Collector. It needs wiki space by itself :)
Basically it uses C++ native libraries (vector, delete, ...) and doesn't depend on other jcpp projects.


##### _jcpp.core.java-tests_

Contains java tests that will serialize different type of objects and marshal them into files so that C++ tests unmarshal them and test that Object serialization is working.

##### _jcpp.core.tests_

Contains C++ tests that cover lang project. These tests will use produced files by java-tests project and unmarshal the objects and assert them to the expected reference.
For the time being a run script assembles all dependencies and run the tests. The tests are written using junit project ...

##### _jcpp.core.java-rmi_

This project contains the Java version of a RMI module.

##### _jcpp.core.java-rmi-tests_

This project is used to test interoperability between C++ and Java.

##### _jcpp.core.rmi_

This project contains the C++ version of a RMI module.

##### _jcpp.core.rmi-tests_

This project is used to test interoperability between C++ and Java.

##### _jcpp.core.util-concurrent_

This project contains the C++ version jcpp.util.concurrent

##### _jcpp.core.java-util-concurrent-tests_

Like previously this project aims is to marshal Java objects that will be unmarshalled by C++ test project.

##### _jcpp.core.util-concurrent-tests_

This project contains tests of util-concurrent project and uses previous project output in order to test the unmarshalling.

##### _jcpp.core.jcpp-exe_

Between all C++ projects, this project is the only project that produces an executable. All C++ projects produces libraries. The only main uses like Java: loading classes using classloaders, loading the class given its name, finding the static method main and invoking it using the provided arguments from the command line.
It is quite powerful as it allows us to have only one executable. 
The project uses jcpp.cli in order to parse the command line arguments.


# jcpp.junit



# jcpp.cli



# jcpp.xml



# jcpp.build



# jcpp.tools


