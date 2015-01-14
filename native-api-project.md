The entry point to the APIs provided by the native layer.
A native factory class allows us to access to all other native factories that are defined in the native-include project and implemented in native-unix and native-windows project.

```
class NativeFactory{

    static NativeSystem* getNativeSystem()

    static NativeFileFactory* getNativeFileFactory()

    static NativeThreadFactory* getNativeThreadFactory()

    static NativeIOFactory* getNativeIOFactory()

    static NativeNetFactory* getNativeNetFactory()

    static NativeProcessFactory* getNativeProcessFactory()

    static NativeLibraryFactory* getNativeLibraryFactory()
}
```