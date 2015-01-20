Every main project has a project containing its tests. Some of the tests are run during the compilation, others should be started using a script. The latest case should be enhanced later on, so that it can be done using a maven plugin.

#### Native-tests

This project contains unit tests which aim is to test all the native layer. All the provided API should have a coverage and be tested using this project.
It can also be an indication to the upper layer how the native API works, as it is using the same API.

This project doesn't use junit project as it's layer is below the JCPP one. The tests are run during compile time.

#### core.tests

This project contains unit tests which aim is to test the lang project. This is the main test project and its coverage should be always enhanced. For the moment, it is covering all un/marshalling of simple types and complex objects. It uses junit framework to run the tests.

Here is a test run:

```

D:\github\charb\jcpp\core\tests>run.bat

D:\github\charb\jcpp\core\tests>mkdir assembly
A subdirectory or file assembly already exists.

D:\github\charb\jcpp\core\tests>copy ..\..\native\windows\target\nar\native-windows-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\native-windows-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\tests>copy ..\..\native\include\target\nar\native-include-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\native-include-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\tests>copy ..\..\native\api\target\nar\native-api-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\native-api-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\tests>copy ..\..\core\lang\target\nar\core-lang-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\core-lang-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\tests>copy ..\..\core\util-concurrent\target\nar\core-util-concurrent-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\core-util-concurrent-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\tests>copy ..\..\core\jcpp-exe\target\nar\jcpp-exe-1.0-amd64-Windows-msvc-executable\bin\amd64-Windows-msvc\jcpp-exe.exe assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\tests>copy ..\..\junit\target\nar\jcpp-junit-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\jcpp-junit-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\tests>copy ..\..\cli\target\nar\jcpp-cli-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\jcpp-cli-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\tests>copy ..\..\core\tests\target\nar\core-tests-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\core-tests-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\tests>cd assembly

D:\github\charb\jcpp\core\tests\assembly>jcpp-exe -Dk1=v1 -Dk2=v2 -Dk3=v3 -classpath=jcpp-junit-1.0.dll;core-util-concurrent-1.0.dll;core-tests-1.0.dll -classname=junit.textui.TestRunner jcpp.JCPPTestSuite
....java.io.CharConversionException:The exception to test
        at jcpp.io.CharConversionExceptionTest.testWrite(CharConversionExceptionTest.java:27)
        at sun.reflect.NativeMethodAccessorImpl.invoke0(NativeMethodAccessorImpl.java:-2)
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:606)
        at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
        at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
        at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
        at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
        at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
        at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
        at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
        at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
        at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
        at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
        at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
        at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
        at org.junit.internal.runners.statements.RunBefores.evaluate(RunBefores.java:26)
        at org.junit.internal.runners.statements.RunAfters.evaluate(RunAfters.java:27)
        at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
        at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:264)
        at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:153)
        at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:124)
        at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:200)
        at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:153)
        at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:103)
Caused by:
java.io.CharConversionException:This is the cause
        at jcpp.io.CharConversionExceptionTest.testWrite(CharConversionExceptionTest.java:26)
        at sun.reflect.NativeMethodAccessorImpl.invoke0(NativeMethodAccessorImpl.java:-2)
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:606)
        at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
        at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
        at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
        at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
        at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
        at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
        at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
        at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
        at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
        at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
        at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
        at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
        at org.junit.internal.runners.statements.RunBefores.evaluate(RunBefores.java:26)
        at org.junit.internal.runners.statements.RunAfters.evaluate(RunAfters.java:27)
        at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
        at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:264)
        at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:153)
        at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:124)
        at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:200)
        at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:153)
        at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:103)
java.io.CharConversionException:The exception to test
.........
Time: 32

OK (94 tests)


D:\github\charb\jcpp\core\tests\assembly>cd ..

D:\github\charb\jcpp\core\tests>
```

#### util-concurrent-tests

This project tests the util-concurrent project. It is using the junit framework, and tests the executor services, the lock, the atomic objects, ...

Here is a test run:

```

D:\github\charb\jcpp\core\util-concurrent-tests>run.bat

D:\github\charb\jcpp\core\util-concurrent-tests>mkdir assembly
A subdirectory or file assembly already exists.

D:\github\charb\jcpp\core\util-concurrent-tests>copy ..\..\native\windows\target\nar\native-windows-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\native-windows-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\util-concurrent-tests>copy ..\..\native\include\target\nar\native-include-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\native-include-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\util-concurrent-tests>copy ..\..\native\api\target\nar\native-api-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\native-api-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\util-concurrent-tests>copy ..\..\core\lang\target\nar\core-lang-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\core-lang-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\util-concurrent-tests>copy ..\..\core\util-concurrent\target\nar\core-util-concurrent-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\core-util-concurrent-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\util-concurrent-tests>copy ..\..\core\jcpp-exe\target\nar\jcpp-exe-1.0-amd64-Windows-msvc-executable\bin\amd64-Windows-msvc\jcpp-exe.exe assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\util-concurrent-tests>copy ..\..\junit\target\nar\jcpp-junit-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\jcpp-junit-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\util-concurrent-tests>copy ..\..\cli\target\nar\jcpp-cli-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\jcpp-cli-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\util-concurrent-tests>copy ..\..\core\tests\target\nar\core-tests-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\core-tests-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\util-concurrent-tests>copy ..\..\core\util-concurrent-tests\target\nar\core-util-concurrent-tests-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\core-util-concurrent-tests-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\util-concurrent-tests>cd assembly

D:\github\charb\jcpp\core\util-concurrent-tests\assembly>jcpp-exe -classpath=jcpp-cli-1.0.dll;core-lang-1.0.dll;jcpp-junit-1.0.dll;core-util-concurrent-1.0.dll;core-tests-1.0.dll;core-util-concurrent-tests-1.0.dll -classname=junit.textui.TestRunner jcpp.util.concurrent.ConcurrentTestSuite
.java.util.concurrent.BrokenBarrierException:The exception to test
        at jcpp.util.concurrent.BrokenBarrierExceptionTest.testWrite(BrokenBarrierExceptionTest.java:29)
        at sun.reflect.NativeMethodAccessorImpl.invoke0(NativeMethodAccessorImpl.java:-2)
        at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
        at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
        at java.lang.reflect.Method.invoke(Method.java:606)
        at org.junit.runners.model.FrameworkMethod$1.runReflectiveCall(FrameworkMethod.java:47)
        at org.junit.internal.runners.model.ReflectiveCallable.run(ReflectiveCallable.java:12)
        at org.junit.runners.model.FrameworkMethod.invokeExplosively(FrameworkMethod.java:44)
        at org.junit.internal.runners.statements.InvokeMethod.evaluate(InvokeMethod.java:17)
        at org.junit.runners.ParentRunner.runLeaf(ParentRunner.java:271)
        at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:70)
        at org.junit.runners.BlockJUnit4ClassRunner.runChild(BlockJUnit4ClassRunner.java:50)
        at org.junit.runners.ParentRunner$3.run(ParentRunner.java:238)
        at org.junit.runners.ParentRunner$1.schedule(ParentRunner.java:63)
        at org.junit.runners.ParentRunner.runChildren(ParentRunner.java:236)
        at org.junit.runners.ParentRunner.access$000(ParentRunner.java:53)
        at org.junit.runners.ParentRunner$2.evaluate(ParentRunner.java:229)
        at org.junit.internal.runners.statements.RunBefores.evaluate(RunBefores.java:26)
        at org.junit.internal.runners.statements.RunAfters.evaluate(RunAfters.java:27)
        at org.junit.runners.ParentRunner.run(ParentRunner.java:309)
        at org.apache.maven.surefire.junit4.JUnit4Provider.execute(JUnit4Provider.java:264)
        at org.apache.maven.surefire.junit4.JUnit4Provider.executeTestSet(JUnit4Provider.java:153)
        at org.apache.maven.surefire.junit4.JUnit4Provider.invoke(JUnit4Provider.java:124)
        at org.apache.maven.surefire.booter.ForkedBooter.invokeProviderInSameClassLoader(ForkedBooter.java:200)
        at org.apache.maven.surefire.booter.ForkedBooter.runSuitesInProcess(ForkedBooter.java:153)
        at org.apache.maven.surefire.booter.ForkedBooter.main(ForkedBooter.java:103)
Caused by:

Time: 24

OK (14 tests)


D:\github\charb\jcpp\core\util-concurrent-tests\assembly>cd ..

D:\github\charb\jcpp\core\util-concurrent-tests>
```

#### rmi-tests

This project tests the C++ RMI module. In order for it to work, the Java version of the JCPP RMI server should also be running.

Here is the Java test run:

```

D:\github\charb\jcpp\core\java-rmi-tests>run.bat

D:\github\charb\jcpp\core\java-rmi-tests>d:\java\jdk1.7.0_51-x64\bin\java -cp target\core-java-rmi-tests-1.0-jar-with-dependencies.jar jcpp.rmi.server.RMIServerTest
2015/01/20 19:33:12:963 EET [DEBUG] ObjectInformation - Exported ObjectInformation[Id[jcpp.rmi.server.connection.IRegistry], Object[jcpp.rmi.server.connection.Registry@63f78dde]]
2015/01/20 19:33:12:967 EET [DEBUG] ObjectInformation - Exported ObjectInformation[Id[jcpp.rmi.server.connection.IServer], Object[Server[EndPoint[Address[toto:9876], Site[site1]], jcpp.rmi.server.transport.Transport@5981f6b]]]
2015/01/20 19:33:12:969 EET [DEBUG] ObjectInformation - Exported ObjectInformation[Id[jcpp.rmi.server.connection.IGC], Object[jcpp.rmi.server.connection.GC@4636acab]]
2015/01/20 19:33:12:970 EET [DEBUG] ObjectInformation - Exported ObjectInformation[Id[jcpp.rmi.server.connection.IGCClient], Object[jcpp.rmi.server.connection.GCClient@39223bf0]]
2015/01/20 19:33:12:971 EET [DEBUG] ObjectInformation - Exported ObjectInformation[Id[jcpp.rmi.server.connection.invocation.IInvocationQueue], Object[jcpp.rmi.server.connection.invocation.InvocationQueue@539b60bb]]
2015/01/20 19:33:13:011 EET [DEBUG] ObjectInformation - Exported ObjectInformation[Id[jcpp.rmi.server.IRemoteSample], Object[jcpp.rmi.server.RemoteSample@421d3c0b]]
2015/01/20 19:33:47:554 EET [DEBUG] ObjectInformation - Exported ObjectInformation[Id[jcpp.rmi.server.IRemoteSample], Object[jcpp.rmi.server.RemoteSample@421d3c0b]] to GC.EndPointInfo[RemoteEndPoint: EndPoint[Address[toto:9998], Site[site1]], # of exportedObjects: 1]
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!debut de checkCallback!!!!!!!!!!!!!!!!!!!!!!!!!
rs==Proxy[ObjectPointer[EndPoint[Address[toto:9998], Site[site1]][Id:jcpp.rmi.server.IRemoteSample]], Interfaces[interface jcpp.rmi.server.IRemoteSample]]
rs.getSampleObject()==[bool1:false][byte1:123][c1:c][d1:456.0][f1:789.0][l1:124][s1:235][i1:345][rs:Proxy[ObjectPointer[EndPoint[Address[toto:9998], Site[site1]][Id:jcpp.rmi.server.IRemoteSample]], Interfaces[interface jcpp.rmi.server.IRemoteSample]]]

```

Here is the C++ tests run: 

```

D:\github\charb\jcpp\core\rmi-tests>run.bat

D:\github\charb\jcpp\core\rmi-tests>mkdir assembly
A subdirectory or file assembly already exists.

D:\github\charb\jcpp\core\rmi-tests>copy ..\..\native\windows\target\nar\native-windows-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\native-windows-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\rmi-tests>copy ..\..\native\include\target\nar\native-include-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\native-include-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\rmi-tests>copy ..\..\native\api\target\nar\native-api-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\native-api-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\rmi-tests>copy ..\..\core\lang\target\nar\core-lang-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\core-lang-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\rmi-tests>copy ..\..\core\util-concurrent\target\nar\core-util-concurrent-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\core-util-concurrent-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\rmi-tests>copy ..\..\core\jcpp-exe\target\nar\jcpp-exe-1.0-amd64-Windows-msvc-executable\bin\amd64-Windows-msvc\jcpp-exe.exe assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\rmi-tests>copy ..\..\junit\target\nar\jcpp-junit-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\jcpp-junit-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\rmi-tests>copy ..\..\cli\target\nar\jcpp-cli-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\jcpp-cli-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\rmi-tests>copy ..\..\core\tests\target\nar\core-tests-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\core-tests-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\rmi-tests>copy ..\..\core\util-concurrent-tests\target\nar\core-util-concurrent-tests-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\core-util-concurrent-tests-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\rmi-tests>copy ..\..\core\rmi\target\nar\core-rmi-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\core-rmi-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\rmi-tests>copy ..\..\core\rmi-tests\target\nar\core-rmi-tests-1.0-amd64-Windows-msvc-shared\lib\amd64-Windows-msvc\shared\core-rmi-tests-1.0.dll assembly
        1 file(s) copied.

D:\github\charb\jcpp\core\rmi-tests>cd assembly

D:\github\charb\jcpp\core\rmi-tests\assembly>jcpp-exe -classpath=jcpp-cli-1.0.dll;core-lang-1.0.dll;jcpp-junit-1.0.dll;core-util-concurrent-1.0.dll;core-tests-1.0.dll;core-util-concurrent-tests-1.0.dll;core-rmi-1.0.dll;core-rmi-tests-1.0.dll -classname=junit.textui.TestRunner jcpp.rmi.server.RMIServerTestSuite
.Lookup returns ==Proxy[InvocationHandler:Proxy[ObjectPointer[EndPoint[Address[pcyazbeck.lb.murex.com:9875]:site1][Id:jcpp.rmi.server.connection.IRegistry]], Interfaces[jcpp.rmi.server.connection.IRegistry]]][Interfaces:jcpp.rmi.server.connection.IRegistry,]
List returns == [Ljava.lang.String;@75584608
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [0]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [1]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [2]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [3]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [4]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [5]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [6]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [7]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [8]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [9]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [10]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [11]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [12]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [13]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [14]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [15]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [16]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [17]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [18]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [19]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [20]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [21]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [22]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [23]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [24]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [25]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IServer
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGCClient
2=class java.lang.String
3=jcpp.rmi.server.connection.IGC
3=class java.lang.String
4=jcpp.rmi.server.connection.IRegistry
4=class java.lang.String
Call [26]:
```

