Here is list that describes object mapping between jcpp and java

    int <=> JPrimitiveInt

    double <=> JPrimitiveDouble

    float <=> JPrimitiveFloat

    byte <=> JPrimitiveByte

    boolean <=> JPrimitiveBoolean

    short <=> JPrimitiveShort

    long <=> JPrimitiveLong

    int[] <=> JPrimitiveIntArray

    double[] <=> JPrimitiveDoubleArray

    float[] <=> JPrimitiveFloatArray

    byte[] <=> JPrimitiveByteArray

    boolean[] <=> JPrimitiveBooleanArray

    short[] <=> JPrimitiveShortArray

    long[] <=> JPrimitiveLongArray

    Object[] <=> JPrimitiveObjectArray

    Class <=> JClass

    Object <=> JObject

    Method <=> JMethod

the list is quite big even for the first version :) In general an object p0.p1.p2.p3.ObjectName is translated in a C++ objet with namespace p0::p1::p2::p3 and with a class name JObjectName

You can take a look at the existing classes and see very easily the mapping with the native java classes.

Digging the concept will allow us one day to be able to translate Java code into C++ code :)
