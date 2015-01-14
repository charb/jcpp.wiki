Like in Java, all objects should extend jcpp::lang::JObject. 

There are few types of objects that don't : interfaces, packages and annotations.

### *Basic types*

Every Java basic type has a JCPP object that corresponds to it:

   * int <=> jcpp::lang::JPrimitiveInt

   * double <=> jcpp::lang::JPrimitiveDouble

   * float <=> jcpp::lang::JPrimitiveFloat

   * byte <=> jcpp::lang::JPrimitiveByte

   * boolean <=> jcpp::lang::JPrimitiveBoolean

   * short <=> jcpp::lang::JPrimitiveShort

   * long <=> jcpp::lang::JPrimitiveLong

   * char <=> jcpp::lang::JPrimitiveChar


### *Arrays*

Java array types have also corresponding JCPP objects

   * int[] <=> jcpp::lang::JPrimitiveIntArray

   * double[] <=> jcpp::lang::JPrimitiveDoubleArray

   * float[] <=> jcpp::lang::JPrimitiveFloatArray

   * byte[] <=> jcpp::lang::JPrimitiveByteArray

   * boolean[] <=> jcpp::lang::JPrimitiveBooleanArray

   * short[] <=> jcpp::lang::JPrimitiveShortArray

   * long[] <=> jcpp::lang::JPrimitiveLongArray

   * Object[] <=> jcpp::lang::JPrimitiveObjectArray

   * char[] <=> jcpp::lang::JPrimiticeCharArray

### *Remaining types*

All other remaining objects in Java should have an equivalent in JCPP. If there aren't, that means that they are not yet implemented !

For every Java package in the JDK, we have a JCPP namespace corresponding to it.
For example:

   * java.lang <=> jcpp::lang
   * java.util <=> jcpp::util
   * java.net <=> jcpp::net
   * java.io <=> jcpp::io

For every Java object in the JDK, we have a JCPP object corresponding to it having the following rules:

   * it has the corresponding jcpp namespace/package
   * it start with 'J'

For example jcpp::lang::JClass, jcpp::lang::JObject, jcpp::lang::reflect::JMethod, ...


### *Interfaces*

Interfaces have another object hierarchy than classes. All JCPP interfaces extends jcpp::lang::JInterface.
For example: jcpp::io::JSerializable, jcpp::util::JComparator, ...

Even if C++ language allows multiple polymorphism, JCPP module like in Java forbids it. Of course, it cannot forbids it at compile time, but most of JCPP features won't work correctly.


### *Packages*

In order to ease reflection, jcpp::lang::reflect::JPackage object is introduced. It is not exactly the same object than in Java. Its API provides us a way to get the following informations:

   * all classes of the current package. Here the package can be understood like folder
   * the parent package
   * all the children packages

This allows us to introduce the notion of a classloader. Of course the notion is not as powerful as in Java, but it offers features that are helpful for introspection. To be checked in another documentation.

### *Annotations*

Basic classes that represent an annotation exist. The feature is not completely implemented.