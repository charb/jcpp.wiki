Memory management is one of the hardest things to solve in order to have a working JCPP with its powerful features.


#### **How is it possible to solve it?**

   * **Using [RAI](http://en.wikipedia.org/wiki/Resource_Acquisition_Is_Initialization)**

This solution uses a C++ feature that all C++ compilers provide. Because we wanted to keep a very nice and easy API for JCPP, such solution couldn't be chosen.

   * **Using [Boehm Garbage Collector](http://en.wikipedia.org/wiki/Boehm_garbage_collector) **

This solution intervene at the level of the compilers and add a layer at the memory creation. Solution was not chosen because of its deep integration with compilers.

#### **How JCPP does it**

JCPP uses a [Mark and sweep](http://www.brpreiss.com/books/opus5/html/page424.html) algorithm. 

In order to do so, here are the elements needed for the algorithm.

   * First, we need to be able to reach all the created JObject. 

Obviously, JCPP manages the memory of its created objects, the ones that extend jcpp::lang::JObject, and not any C++ objects. So each time a JCPP object is created, a JObject constructor is called which allows us to list all the JCPP objects that should be managed.

   * How to list the root objects ? 

The root objects are the following ones:

      * the static objects

      * 


* Explain global algorithm
* Explain how CDT/Maven plugin helps
* Explain more advanced things like: what is the generated code, ...