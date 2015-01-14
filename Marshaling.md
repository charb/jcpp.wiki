Having the same basic objects and reflection features than in Java allows us to have the same features for marshaling/object serialization.

jcpp::io offers the same functionnalities/objects than java.io.

The most important objects for serialization are:

```
JObjectOutputStream{

    void writeObject(JObject)
}

JObjectInputStream{

    JObject readObject()
}
```

Most of java.io objects are implemented ...