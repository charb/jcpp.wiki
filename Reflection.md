The aim is to provide reflection functionalities as rich as in Java.

There are plenty of solutions in C++, which I am not plenty aware of :)

I wanted to have something identical to Java with a Class definition that contains Method, Field, ..., with the same kind of introspection that we can get.

That's why we have the following objects and packages.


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


