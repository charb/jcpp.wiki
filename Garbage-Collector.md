Memory management is one of the hardest thing to solve in order to have a working JCPP with its powerful features.


#### **How is it possible to solve it?**

   * **Using [RAI](http://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization)**

This solution uses a C++ feature that all C++ compilers provide. Because we wanted to keep a very nice and easy API for JCPP, such solution couldn't be chosen.

   * **Using [Boehm Garbage Collector](http://en.wikipedia.org/wiki/Boehm_garbage_collector)**

This solution intervene at the level of the compilers and add a layer at the memory creation. Solution was not chosen because of its deep integration with compilers.

#### **How JCPP does it**

JCPP uses a [Mark and sweep](http://www.brpreiss.com/books/opus5/html/page424.html) algorithm. 

In order to do so, here are the elements needed for the algorithm.

   * First, we need to be able to reach all the created JObject

Obviously, JCPP manages the memory of its created objects, the ones that extend jcpp::lang::JObject, and not any C++ objects. So each time a JCPP object is created, a JObject constructor is called which allows us to list all the JCPP objects that should be managed.

   * How to list the root objects ? 

The root objects are the following ones:

      1. all objects of static fields

      2. all variables and parameters declared in the current running methods

      3. all fields of objects which have at least one running method


JCPP uses CDT and Maven in order to have an updated list of the previously described roots. Before compiling, JCPP parses the C++ source code and generates new source code containing the original code with extra code that intercept needed method calls, field declarations, ...

You can see it like a kind of [Aspect Oriented Programming](http://en.wikipedia.org/wiki/Aspect-oriented_programming) 

JCPP is adding needed code in order to intercept the following:

      1. all JCPP constructors call

      2. all JCPP static fields

      3. all parameters and variables declared in methods

      4. all JCPP method calls 

On runtime, all the intercepted calls and fields will fill a structure that will represent the created objects, the current invoked methods, their parameters, the used variables, ...


   * How to list the reachable objects from the root ones ?

As you already noticed while explaining how reflection works, this part is very easy. CDT and Maven are used, and code is added in order to have reflection at runtime. And once we have reflection at runtime, it is very easy to traverse the graph of objects starting from the root objects.


   * How does everything works together ?

The jcpp.core.gc is the module implementing the Garbage Collector. It doesn't depend on any JCPP project and uses native C++ structure, and some API from the native layer.

Currently, collecting the unused objects is done in a simple way that should be enhanced after. A daemon thread wakes up, pauses all other threads, get all objects, and remove from the previous set all root objects and the reachable ones. Remains the unused ones that are killed using another asynchronous thread.

Obviously, it is far from having the same results than current Java GC. The excellent news is that we opened the door to have the same performance than in Java, and all lessons learned from Java GC can be used to enhance JCPP GC.


* Explain how CDT/Maven plugin helps

* Explain more advanced things like: what is the generated code, ...