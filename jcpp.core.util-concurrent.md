This project is the implementation of the JDK package java.util.concurrent.

### **jcpp::util::concurrent**

An important part of the classes of java.util.concurrent are implemented concerning Executor and the ExecutorService. Here is a sample code using it:

```
    JExecutorService* executor=JExecutors::newCachedThreadPool();

    JPrimitiveObjectArray* futures=new JPrimitiveObjectArray(JFuture::getClazz(),5);
    for (jint i=0;i<futures->size();i++){
        JFuture* future=executor->submit(new JCallableExecutorService());
        futures->set(i,dynamic_cast<JObject*>(future));
    }
    
    jint total=0;
    for (jint i=0;i<futures->size();i++){
        JFuture* future=dynamic_cast<JFuture*>(futures->get(i));
        future->get();
    }
    
    executor->shutdown();
```

### **jcpp::util::concurrent::locks**

This package uses native mutex in order to implement the lock and condition objects.

### **jcpp::util::concurrent::atomic**

Atomic objects are implemented simply by using a synchronized block.