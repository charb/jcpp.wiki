In order to have a very rich and easy RMI module, once should have a very rich and easy way to do reflection.
Both are highly related and well solved in Java and within the JDK.

JCPP uses the same principles and provides the same features of reflection than Java.

# **Introduction**

Like in Java, JCPP defines the following features for doing reflection :

   * jcpp:lang::JClass provides reflection features
   * jcpp::lang::reflect contain JMethod, JConstructor, JField, ...
   * from any object instance, we can access to a its JClass by calling its getClass() method
   * from any class type, we can access to its JClass by calling its static method ::getClazz()

# **JObject reflection**

As previously described, JObject is the parent of all objects like in Java (except for interfaces, packages and annotations). Here are the 2 available methods that allows reflection:

``` 
JObject{

    JClass getClass()

    static JClass getClazz()
} 
```


# **JInterface reflection**

All JCPP interfaces should inherit JInterface and shouldn't inherit JObject obviously. And as in the case of JObject, it has the same 2 methods that allows reflection.

```
JInterface{

   JClass getClass()

   static JClass getClazz()
}
```

# **JPackage reflection**

JPackage lists all contained classes of the current package with its parent and children packages.

```
JPackage{

    JPackage getSuperPackage()

    JList* getPackages()

    JList*  getClasses()
}
```


# **jcpp::net::JURLClassLoader**

Obviously, JCPP does not intervene at the low level of the compilation step and the linking step.
Built libraries will be compiled and linked normally, having even dependencies on JCPP ones.

JCPP classloader is simply a map of [class_name => JClass] . The aim is to implement the method loadClass(JString) in the jcpp::lang::JClassLoader. For the moment, only one classloader is implemented and it is JURLClassLoader.

JURLClassLoader takes as input a set of libraries path and loads them in memory. 
After that, it gets an interface object JPackageLoader, which should return all JPackage roots that this library provides. Once we have the roots, traversing all packages and adding all encountered classes in the JClassLoader map is straightforward.

JURLClassLoader is used to implement the only executable that JCPP has, jcpp-exe. This executable is like 'java' executable. It takes as input:

   * a classpath composed of a list of files that corresponds to the libraries that provide a JPackageLoader

   * a classname which will be the class to load from the created JURLClassLoader. 
     Once the class loaded, the C++ main will look for a JCPP main which should be static and have jcpp::lang::JString[] as a parameter

   * a set of arguments that will be passed to the JCPP main

Clearly, this feature is a benefit from having reflection. One C++ main is enough to be able to run any JCPP main: load its class using classloader, find the static main method, and invoke it passing the command line arguments!
 

