This page explains the different maven projects.

# jcpp.native

The native layer abstracts all OS calls and provides a uniform API to all the above layers.
In all above layers, there should be no use of macros calls based on OS type.
All API provided by this layer starts to look like Java API.

##### jcpp.native.include

The API provided by the native layer. The API provide a homogenous way to access OS functionnalities like File manipulation, Socket read/accept, Threading, Process forking, Library loading, ...

##### jcpp.native.windows

The windows implementation of the native API. Mainly all the API are extended and the implementation uses native windows calls.

##### jcpp.native.unix

The unix implementation of the native API. Mainly all the API are extended and the implementation uses native unix calls.

##### jcpp.native.api

This project is used as an entry point for the native layer.


# jcpp.core

# jcpp.junit

# jcpp.cli

# jcpp.xml

# jcpp.build

# jcpp.tools

