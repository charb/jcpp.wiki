In order to have a very rich and easy RMI module, once should have a very rich and easy way to do reflection.
Both are highly related and well solved in Java and within the JDK.

JCPP uses the same principles and provides the same features of reflection than Java.

# **Introduction**

Like in Java, JCPP defines the following features for doing reflection :

   * jcpp:lang::JClass provides reflection features
   * jcpp::lang::reflect contain JMethod, JConstructor, JField, ...
   * from any object instance, we can access to a its JClass by calling its getClass() method
   * from any class type, we can access to its JClass by calling its static method ::getClazz()


TODO



# Main objects

**_1. JObject_**

JObject is the parent of all objets like in Java except for interfaces, and packages.
From an object we can get its class, a string representation.
We can also get an equivalent to 'MyType.class' in java with the static method getClazz

JObject{

    JClass getClass()

    static JClass getClazz()

}


**_2. JInterface_**

To avoid the famous diamond problem of C++, I introduced JInterface just to mark the interfaces like JSerializable.

JInterface{

   static JClass getClazz()

}

**_3. JPackage_**

I wanted something rich at the level of the introspection so I also added a JPackage object type that will list its parent JPackage, its children and all the classes of the same package.


I took as a convention that Java package is a C++ namespace.
This is usefull to easy classloading ...

JPackage{

    JPackage getSuperPackage()

    JPackage[] getPackages()

    JClass[]  getClasses()

}

Some JPackage examples are JCPP::gePackage, JCPP::IO::getPackage, JCPP::LANG::REFLECT::getPackage, ...

_**4. JClassLoader**_

Same as in Java, we have a JClassLoader that will contain the available JClass.


