Once we have objects and classes that are similar to Java objects and classes, it is quite easy (but long) to have the same marshalling algorithm than in Java.

jcpp.io like java.io package answers that need.

It contains objets that can read/write objects.

JObjectOutputStream{

void writeObject(JObject)

}

JObjectInputStream{

JObject readObject()

}

Tests are green, still lots of test cases have to be added :)
