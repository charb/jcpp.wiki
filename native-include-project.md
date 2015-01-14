Defines the API that abstracts all OS native calls. All above layers that depends on this layer should not depend on any OS specific functionality as it should be abstracted by this layer.

Here are the different abstracted native APIs.

#### **String manipulation**

jcpp::native::api::NativeString is composed of an array of jchar, which has the same characteristics than Java char type. This string representation is the only string representation that will be used in all JCPP modules when dealing with strings.

#### **File manipulation**

jcpp::native::api::file::NativeFile abstracts a file object and allows to do all possible file manipulation read/write/chmod/delete/create/copy/move/... 

#### **IO manipulation**

Provides objects that will allow us to read from input streams and write into output streams. The streams can be created from files, sockets or standard console.

#### **Library manipulation**

Allows us to load a library from a file path and look for a declared function given its name. 

This is used to load libraries that are declared in the classpath and create a classloader containing all declared classes of the loaded libraries.

#### **Network manipulation**

For the time being, the following features are implemented:
   * socket: open, close, read, write, ...
   * serversocket: open, accept, close, ...
   * InetAddress: get localhost, get all local InetAddress, ...

Asynchronous features are not yet implemented. 

#### **Thread manipulation**

An abstraction of a thread is available and executes a NativeRunnable object.

NativeMutex used to implement synchronization blocks are implemented, as well as NativeCondition class.

#### **Process manipulation**

An abstraction of a process is available jcpp::native::process::NativeProcess that allows to read informations about the process. A NativeProcessBuilder class allows us to fork new processes and monitor them.

#### **System manipulation**

Allows to read system environments values like current time, line separator, ...