**You have C or C++ code that needs to communicate with Java code**

That context triggered the project. Initially the need was to have an RPC module that can work using different languages like Java and C++ with the same performances and features than RMI, the native RPC module of Java.

JCPP provides a RPC module, containing more features than RMI, written in Java and in C++.

**You come from a Java background and are lost in C/C++ world**

In Java world, everything is a reference and we don't play with the memory address. 
JCPP keeps the same spirit than Java. All basic APIs are the same than the Java one, and everything is a pointer.
There is no manipulation of the memory, no template usage, no memory handling (only calls to new operator), no operator overloading, ...

It might be shocking if we are used to C++, but when we come from Java world it is straightforward.

**You need an open-source projects that are easy to find in Java and not in C++**

There are very few C++ open-source projects and the few powerful ones are very difficult to code review or to patch. Their readability is quite challenging. Of course you can find Java open-source projects that have the same issue, but the most used ones are very easy to read and debug.

**You need the same cross platform features that you have in Java but harder to find in C++**




