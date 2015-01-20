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
.java.io.EOFException:The exception to test
        at jcpp.io.EOFExceptionTest.testWrite(EOFExceptionTest.java:27)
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
java.io.EOFException:This is the cause
        at jcpp.io.EOFExceptionTest.testWrite(EOFExceptionTest.java:26)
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
java.io.EOFException:The exception to test
.java.io.FileNotFoundException:The exception to test
        at jcpp.io.FileNotFoundExceptionTest.testWrite(FileNotFoundExceptionTest.java:27)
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
java.io.FileNotFoundException:This is the cause
        at jcpp.io.FileNotFoundExceptionTest.testWrite(FileNotFoundExceptionTest.java:26)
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
java.io.FileNotFoundException:The exception to test
.java.io.InterruptedIOException:The exception to test
        at jcpp.io.InterruptedIOExceptionTest.testWrite(InterruptedIOExceptionTest.java:28)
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
java.io.InterruptedIOException:This is the cause
        at jcpp.io.InterruptedIOExceptionTest.testWrite(InterruptedIOExceptionTest.java:26)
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
java.io.InterruptedIOException:The exception to test
.java.io.InvalidClassException:The exception to test
        at jcpp.io.InvalidClassExceptionTest.testWrite(InvalidClassExceptionTest.java:28)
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
java.io.InvalidClassException:This is the cause
        at jcpp.io.InvalidClassExceptionTest.testWrite(InvalidClassExceptionTest.java:26)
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
java.io.InvalidClassException:The exception to test
.java.io.InvalidObjectException:The exception to test
        at jcpp.io.InvalidObjectExceptionTest.testWrite(InvalidObjectExceptionTest.java:27)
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
java.io.InvalidObjectException:This is the cause
        at jcpp.io.InvalidObjectExceptionTest.testWrite(InvalidObjectExceptionTest.java:26)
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
java.io.InvalidObjectException:The exception to test
.java.io.IOError:java.io.IOError
        at jcpp.io.IOErrorTest.testWrite(IOErrorTest.java:27)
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
java.io.IOError:
        at jcpp.io.IOErrorTest.testWrite(IOErrorTest.java:26)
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
java.io.IOError:
.java.io.IOException:The exception to test
        at jcpp.io.IOExceptionTest.testWrite(IOExceptionTest.java:27)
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
java.io.IOException:This is the cause
        at jcpp.io.IOExceptionTest.testWrite(IOExceptionTest.java:26)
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
java.io.IOException:The exception to test
.java.io.NotActiveException:The exception to test
        at jcpp.io.NotActiveExceptionTest.testWrite(NotActiveExceptionTest.java:27)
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
java.io.NotActiveException:This is the cause
        at jcpp.io.NotActiveExceptionTest.testWrite(NotActiveExceptionTest.java:26)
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
java.io.NotActiveException:The exception to test
.java.io.NotSerializableException:The exception to test
        at jcpp.io.NotSerializableExceptionTest.testWrite(NotSerializableExceptionTest.java:27)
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
java.io.NotSerializableException:This is the cause
        at jcpp.io.NotSerializableExceptionTest.testWrite(NotSerializableExceptionTest.java:26)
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
java.io.NotSerializableException:The exception to test
.java.io.StreamCorruptedException:The exception to test
        at jcpp.io.StreamCorruptedExceptionTest.testWrite(StreamCorruptedExceptionTest.java:27)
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
java.io.StreamCorruptedException:This is the cause
        at jcpp.io.StreamCorruptedExceptionTest.testWrite(StreamCorruptedExceptionTest.java:26)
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
java.io.StreamCorruptedException:The exception to test
.java.io.SyncFailedException:The exception to test
        at jcpp.io.SyncFailedExceptionTest.testWrite(SyncFailedExceptionTest.java:27)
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
java.io.SyncFailedException:This is the cause
        at jcpp.io.SyncFailedExceptionTest.testWrite(SyncFailedExceptionTest.java:26)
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
java.io.SyncFailedException:The exception to test
.java.io.UnsupportedEncodingException:The exception to test
        at jcpp.io.UnsupportedEncodingExceptionTest.testWrite(UnsupportedEncodingExceptionTest.java:27)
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
java.io.UnsupportedEncodingException:This is the cause
        at jcpp.io.UnsupportedEncodingExceptionTest.testWrite(UnsupportedEncodingExceptionTest.java:26)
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
java.io.UnsupportedEncodingException:The exception to test
.java.io.UTFDataFormatException:The exception to test
        at jcpp.io.UTFDataFormatExceptionTest.testWrite(UTFDataFormatExceptionTest.java:27)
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
java.io.UTFDataFormatException:This is the cause
        at jcpp.io.UTFDataFormatExceptionTest.testWrite(UTFDataFormatExceptionTest.java:26)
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
java.io.UTFDataFormatException:The exception to test
.java.io.WriteAbortedException:The exception to test
        at jcpp.io.WriteAbortedExceptionTest.testWrite(WriteAbortedExceptionTest.java:27)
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
java.io.WriteAbortedException:This is the cause
        at jcpp.io.WriteAbortedExceptionTest.testWrite(WriteAbortedExceptionTest.java:26)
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
java.io.WriteAbortedException:The exception to test
..java.lang.Exception:The exception to test
        at jcpp.lang.ExceptionTest.testWrite(ExceptionTest.java:27)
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
java.lang.Exception:This is the cause
        at jcpp.lang.ExceptionTest.testWrite(ExceptionTest.java:26)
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
java.lang.Exception:The exception to test
.java.lang.AbstractMethodError:The exception to test
        at jcpp.lang.AbstractMethodErrorTest.testWrite(AbstractMethodErrorTest.java:27)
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
java.lang.AbstractMethodError:This is the cause
        at jcpp.lang.AbstractMethodErrorTest.testWrite(AbstractMethodErrorTest.java:26)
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
java.lang.AbstractMethodError:The exception to test
.java.lang.ArithmeticException:The exception to test
        at jcpp.lang.ArithmeticExceptionTest.testWrite(ArithmeticExceptionTest.java:27)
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
java.lang.ArithmeticException:This is the cause
        at jcpp.lang.ArithmeticExceptionTest.testWrite(ArithmeticExceptionTest.java:26)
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
java.lang.ArithmeticException:The exception to test
.java.lang.ArrayIndexOutOfBoundsException:The exception to test
        at jcpp.lang.ArrayIndexOutOfBoundsExceptionTest.testWrite(ArrayIndexOutOfBoundsExceptionTest.java:27)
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
java.lang.ArrayIndexOutOfBoundsException:This is the cause
        at jcpp.lang.ArrayIndexOutOfBoundsExceptionTest.testWrite(ArrayIndexOutOfBoundsExceptionTest.java:26)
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
java.lang.ArrayIndexOutOfBoundsException:The exception to test
.java.lang.ArrayStoreException:The exception to test
        at jcpp.lang.ArrayStoreExceptionTest.testWrite(ArrayStoreExceptionTest.java:27)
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
java.lang.ArrayStoreException:This is the cause
        at jcpp.lang.ArrayStoreExceptionTest.testWrite(ArrayStoreExceptionTest.java:26)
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
java.lang.ArrayStoreException:The exception to test
.java.lang.AssertionError:The exception to test
        at jcpp.lang.AssertionErrorTest.testWrite(AssertionErrorTest.java:27)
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
java.lang.AssertionError:This is the cause
        at jcpp.lang.AssertionErrorTest.testWrite(AssertionErrorTest.java:26)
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
java.lang.AssertionError:The exception to test
..java.lang.BootstrapMethodError:The exception to test
        at jcpp.lang.BootstrapMethodErrorTest.testWrite(BootstrapMethodErrorTest.java:27)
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
java.lang.BootstrapMethodError:This is the cause
        at jcpp.lang.BootstrapMethodErrorTest.testWrite(BootstrapMethodErrorTest.java:26)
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
java.lang.BootstrapMethodError:The exception to test
....java.lang.ClassCastException:The exception to test
        at jcpp.lang.ClassCastExceptionTest.testWrite(ClassCastExceptionTest.java:27)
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
java.lang.ClassCastException:This is the cause
        at jcpp.lang.ClassCastExceptionTest.testWrite(ClassCastExceptionTest.java:26)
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
java.lang.ClassCastException:The exception to test
.java.lang.ClassCircularityError:The exception to test
        at jcpp.lang.ClassCircularityErrorTest.testWrite(ClassCircularityErrorTest.java:27)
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
java.lang.ClassCircularityError:This is the cause
        at jcpp.lang.ClassCircularityErrorTest.testWrite(ClassCircularityErrorTest.java:26)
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
java.lang.ClassCircularityError:The exception to test
.java.lang.ClassFormatError:The exception to test
        at jcpp.lang.ClassFormatErrorTest.testWrite(ClassFormatErrorTest.java:27)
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
java.lang.ClassFormatError:This is the cause
        at jcpp.lang.ClassFormatErrorTest.testWrite(ClassFormatErrorTest.java:26)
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
java.lang.ClassFormatError:The exception to test
.java.lang.ClassNotFoundException:The exception to test
        at jcpp.lang.ClassNotFoundExceptionTest.testWrite(ClassNotFoundExceptionTest.java:27)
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
java.lang.ClassNotFoundException:This is the cause
        at jcpp.lang.ClassNotFoundExceptionTest.testWrite(ClassNotFoundExceptionTest.java:26)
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
java.lang.ClassNotFoundException:The exception to test
.java.lang.CloneNotSupportedException:The exception to test
        at jcpp.lang.CloneNotSupportedExceptionTest.testWrite(CloneNotSupportedExceptionTest.java:27)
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
java.lang.CloneNotSupportedException:This is the cause
        at jcpp.lang.CloneNotSupportedExceptionTest.testWrite(CloneNotSupportedExceptionTest.java:26)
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
java.lang.CloneNotSupportedException:The exception to test
..========Reached==========
ENUM5[StrField:ENUM5,IField:593
ENUM4[StrField:ENUM4,IField:493
ENUM3[StrField:ENUM3,IField:393
ENUM2[StrField:ENUM2,IField:293
ENUM1[StrField:ENUM1,IField:193
=========================
========Expected=========
ENUM5[StrField:ENUM5,IField:593
ENUM4[StrField:ENUM4,IField:493
ENUM3[StrField:ENUM3,IField:393
ENUM2[StrField:ENUM2,IField:293
ENUM1[StrField:ENUM1,IField:193
=========================
========Reached==========
ENUM5[StrField:ENUM5,IField:593
ENUM4[StrField:ENUM4,IField:493
ENUM3[StrField:ENUM3,IField:393
ENUM2[StrField:ENUM2,IField:293
ENUM1[StrField:ENUM1,IField:193
=========================
========Expected=========
ENUM5[StrField:ENUM5,IField:593
ENUM4[StrField:ENUM4,IField:493
ENUM3[StrField:ENUM3,IField:393
ENUM2[StrField:ENUM2,IField:293
ENUM1[StrField:ENUM1,IField:193
=========================
.java.lang.EnumConstantNotPresentException:jcpp.EnumSampleObject.ENUM6
        at jcpp.lang.EnumConstantNotPresentExceptionTest.testWrite(EnumConstantNotPresentExceptionTest.java:26)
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
java.lang.EnumConstantNotPresentException:
.java.lang.Error:The exception to test
        at jcpp.lang.ErrorTest.testWrite(ErrorTest.java:27)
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
java.lang.Error:This is the cause
        at jcpp.lang.ErrorTest.testWrite(ErrorTest.java:26)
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
java.lang.Error:The exception to test
..
java.lang.IllegalAccessError:The exception to test
        at jcpp.lang.IllegalAccessErrorTest.testWrite(IllegalAccessErrorTest.java:27)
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
java.lang.IllegalAccessError:This is the cause
        at jcpp.lang.IllegalAccessErrorTest.testWrite(IllegalAccessErrorTest.java:26)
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
java.lang.IllegalAccessError:The exception to test
.java.lang.IllegalAccessException:The exception to test
        at jcpp.lang.IllegalAccessExceptionTest.testWrite(IllegalAccessExceptionTest.java:27)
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
java.lang.IllegalAccessException:This is the cause
        at jcpp.lang.IllegalAccessExceptionTest.testWrite(IllegalAccessExceptionTest.java:26)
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
java.lang.IllegalAccessException:The exception to test
.java.lang.IllegalArgumentException:The exception to test
        at jcpp.lang.IllegalArgumentExceptionTest.testWrite(IllegalArgumentExceptionTest.java:27)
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
java.lang.IllegalArgumentException:This is the cause
        at jcpp.lang.IllegalArgumentExceptionTest.testWrite(IllegalArgumentExceptionTest.java:26)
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
java.lang.IllegalArgumentException:The exception to test
.java.lang.IllegalMonitorStateException:The exception to test
        at jcpp.lang.IllegalMonitorStateExceptionTest.testWrite(IllegalMonitorStateExceptionTest.java:27)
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
java.lang.IllegalMonitorStateException:This is the cause
        at jcpp.lang.IllegalMonitorStateExceptionTest.testWrite(IllegalMonitorStateExceptionTest.java:26)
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
java.lang.IllegalMonitorStateException:The exception to test
.java.lang.IllegalStateException:The exception to test
        at jcpp.lang.IllegalStateExceptionTest.testWrite(IllegalStateExceptionTest.java:27)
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
java.lang.IllegalStateException:This is the cause
        at jcpp.lang.IllegalStateExceptionTest.testWrite(IllegalStateExceptionTest.java:26)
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
java.lang.IllegalStateException:The exception to test
.java.lang.IllegalThreadStateException:The exception to test
        at jcpp.lang.IllegalThreadStateExceptionTest.testWrite(IllegalThreadStateExceptionTest.java:27)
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
java.lang.IllegalThreadStateException:This is the cause
        at jcpp.lang.IllegalThreadStateExceptionTest.testWrite(IllegalThreadStateExceptionTest.java:26)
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
java.lang.IllegalThreadStateException:The exception to test
.java.lang.IncompatibleClassChangeError:The exception to test
        at jcpp.lang.IncompatibleClassChangeErrorTest.testWrite(IncompatibleClassChangeErrorTest.java:27)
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
java.lang.IncompatibleClassChangeError:This is the cause
        at jcpp.lang.IncompatibleClassChangeErrorTest.testWrite(IncompatibleClassChangeErrorTest.java:26)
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
java.lang.IncompatibleClassChangeError:The exception to test
.java.lang.IndexOutOfBoundsException:The exception to test
        at jcpp.lang.IndexOutOfBoundsExceptionTest.testWrite(IndexOutOfBoundsExceptionTest.java:27)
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
java.lang.IndexOutOfBoundsException:This is the cause
        at jcpp.lang.IndexOutOfBoundsExceptionTest.testWrite(IndexOutOfBoundsExceptionTest.java:26)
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
java.lang.IndexOutOfBoundsException:The exception to test
.java.lang.InstantiationError:The exception to test
        at jcpp.lang.InstantiationErrorTest.testWrite(InstantiationErrorTest.java:27)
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
java.lang.InstantiationError:This is the cause
        at jcpp.lang.InstantiationErrorTest.testWrite(InstantiationErrorTest.java:26)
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
java.lang.InstantiationError:The exception to test
.java.lang.InstantiationException:The exception to test
        at jcpp.lang.InstantiationExceptionTest.testWrite(InstantiationExceptionTest.java:27)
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
java.lang.InstantiationException:This is the cause
        at jcpp.lang.InstantiationExceptionTest.testWrite(InstantiationExceptionTest.java:26)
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
java.lang.InstantiationException:The exception to test
..java.lang.InternalError:The exception to test
        at jcpp.lang.InternalErrorTest.testWrite(InternalErrorTest.java:27)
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
java.lang.InternalError:This is the cause
        at jcpp.lang.InternalErrorTest.testWrite(InternalErrorTest.java:26)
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
java.lang.InternalError:The exception to test
.java.lang.InterruptedException:The exception to test
        at jcpp.lang.InterruptedExceptionTest.testWrite(InterruptedExceptionTest.java:27)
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
java.lang.InterruptedException:This is the cause
        at jcpp.lang.InterruptedExceptionTest.testWrite(InterruptedExceptionTest.java:26)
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
java.lang.InterruptedException:The exception to test
.java.lang.LinkageError:The exception to test
        at jcpp.lang.LinkageErrorTest.testWrite(LinkageErrorTest.java:27)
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
java.lang.LinkageError:This is the cause
        at jcpp.lang.LinkageErrorTest.testWrite(LinkageErrorTest.java:26)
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
java.lang.LinkageError:The exception to test
..java.lang.NegativeArraySizeException:The exception to test
        at jcpp.lang.NegativeArraySizeExceptionTest.testWrite(NegativeArraySizeExceptionTest.java:27)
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
java.lang.NegativeArraySizeException:This is the cause
        at jcpp.lang.NegativeArraySizeExceptionTest.testWrite(NegativeArraySizeExceptionTest.java:26)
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
java.lang.NegativeArraySizeException:The exception to test
.java.lang.NoClassDefFoundError:The exception to test
        at jcpp.lang.NoClassDefFoundErrorTest.testWrite(NoClassDefFoundErrorTest.java:27)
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
java.lang.NoClassDefFoundError:This is the cause
        at jcpp.lang.NoClassDefFoundErrorTest.testWrite(NoClassDefFoundErrorTest.java:26)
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
java.lang.NoClassDefFoundError:The exception to test
.java.lang.NoSuchFieldError:The exception to test
        at jcpp.lang.NoSuchFieldErrorTest.testWrite(NoSuchFieldErrorTest.java:27)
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
java.lang.NoSuchFieldError:This is the cause
        at jcpp.lang.NoSuchFieldErrorTest.testWrite(NoSuchFieldErrorTest.java:26)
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
java.lang.NoSuchFieldError:The exception to test
.java.lang.NoSuchFieldException:The exception to test
        at jcpp.lang.NoSuchFieldExceptionTest.testWrite(NoSuchFieldExceptionTest.java:27)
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
java.lang.NoSuchFieldException:This is the cause
        at jcpp.lang.NoSuchFieldExceptionTest.testWrite(NoSuchFieldExceptionTest.java:26)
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
java.lang.NoSuchFieldException:The exception to test
.java.lang.NoSuchMethodError:The exception to test
        at jcpp.lang.NoSuchMethodErrorTest.testWrite(NoSuchMethodErrorTest.java:27)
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
java.lang.NoSuchMethodError:This is the cause
        at jcpp.lang.NoSuchMethodErrorTest.testWrite(NoSuchMethodErrorTest.java:26)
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
java.lang.NoSuchMethodError:The exception to test
.java.lang.NoSuchMethodException:The exception to test
        at jcpp.lang.NoSuchMethodExceptionTest.testWrite(NoSuchMethodExceptionTest.java:27)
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
java.lang.NoSuchMethodException:This is the cause
        at jcpp.lang.NoSuchMethodExceptionTest.testWrite(NoSuchMethodExceptionTest.java:26)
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
java.lang.NoSuchMethodException:The exception to test
.java.lang.NullPointerException:The exception to test
        at jcpp.lang.NullPointerExceptionTest.testWrite(NullPointerExceptionTest.java:27)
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
java.lang.NullPointerException:This is the cause
        at jcpp.lang.NullPointerExceptionTest.testWrite(NullPointerExceptionTest.java:26)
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
java.lang.NullPointerException:The exception to test
.java.lang.NumberFormatException:The exception to test
        at jcpp.lang.NumberFormatExceptionTest.testWrite(NumberFormatExceptionTest.java:27)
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
java.lang.NumberFormatException:This is the cause
        at jcpp.lang.NumberFormatExceptionTest.testWrite(NumberFormatExceptionTest.java:26)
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
java.lang.NumberFormatException:The exception to test
.java.lang.OutOfMemoryError:The exception to test
        at jcpp.lang.OutOfMemoryErrorTest.testWrite(OutOfMemoryErrorTest.java:27)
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
java.lang.OutOfMemoryError:This is the cause
        at jcpp.lang.OutOfMemoryErrorTest.testWrite(OutOfMemoryErrorTest.java:26)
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
java.lang.OutOfMemoryError:The exception to test
..java.lang.ReflectiveOperationException:The exception to test
        at jcpp.lang.ReflectiveOperationExceptionTest.testWrite(ReflectiveOperationExceptionTest.java:27)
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
java.lang.ReflectiveOperationException:This is the cause
        at jcpp.lang.ReflectiveOperationExceptionTest.testWrite(ReflectiveOperationExceptionTest.java:26)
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
java.lang.ReflectiveOperationException:The exception to test
.java.lang.RuntimeException:The exception to test
        at jcpp.lang.RuntimeExceptionTest.testWrite(RuntimeExceptionTest.java:27)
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
java.lang.RuntimeException:This is the cause
        at jcpp.lang.RuntimeExceptionTest.testWrite(RuntimeExceptionTest.java:26)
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
java.lang.RuntimeException:The exception to test
.java.lang.SecurityException:The exception to test
        at jcpp.lang.SecurityExceptionTest.testWrite(SecurityExceptionTest.java:27)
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
java.lang.SecurityException:This is the cause
        at jcpp.lang.SecurityExceptionTest.testWrite(SecurityExceptionTest.java:26)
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
java.lang.SecurityException:The exception to test
..java.lang.StackOverflowError:The exception to test
        at jcpp.lang.StackOverflowErrorTest.testWrite(StackOverflowErrorTest.java:27)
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
java.lang.StackOverflowError:This is the cause
        at jcpp.lang.StackOverflowErrorTest.testWrite(StackOverflowErrorTest.java:26)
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
java.lang.StackOverflowError:The exception to test
...



java.lang.StringIndexOutOfBoundsException:The exception to test
        at jcpp.lang.StringIndexOutOfBoundsExceptionTest.testWrite(StringIndexOutOfBoundsExceptionTest.java:27)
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
java.lang.StringIndexOutOfBoundsException:This is the cause
        at jcpp.lang.StringIndexOutOfBoundsExceptionTest.testWrite(StringIndexOutOfBoundsExceptionTest.java:26)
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






java.lang.StringIndexOutOfBoundsException:The exception to test
.java.lang.Throwable:The exception to test
        at jcpp.lang.ThrowableTest.testWrite(ThrowableTest.java:27)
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
java.lang.Throwable:This is the cause
        at jcpp.lang.ThrowableTest.testWrite(ThrowableTest.java:26)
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
java.lang.Throwable:The exception to test
.java.lang.TypeNotPresentException:Type TYPE_NAME not present
        at jcpp.lang.TypeNotPresentExceptionTest.testWrite(TypeNotPresentExceptionTest.java:27)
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
java.lang.Exception:This is the cause
        at jcpp.lang.TypeNotPresentExceptionTest.testWrite(TypeNotPresentExceptionTest.java:26)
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
java.lang.TypeNotPresentException:
.java.lang.UnknownError:The exception to test
        at jcpp.lang.UnknownErrorTest.testWrite(UnknownErrorTest.java:27)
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
java.lang.UnknownError:This is the cause
        at jcpp.lang.UnknownErrorTest.testWrite(UnknownErrorTest.java:26)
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
java.lang.UnknownError:The exception to test
.java.lang.UnsatisfiedLinkError:The exception to test
        at jcpp.lang.UnsatisfiedLinkErrorTest.testWrite(UnsatisfiedLinkErrorTest.java:27)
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
java.lang.UnsatisfiedLinkError:This is the cause
        at jcpp.lang.UnsatisfiedLinkErrorTest.testWrite(UnsatisfiedLinkErrorTest.java:26)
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
java.lang.UnsatisfiedLinkError:The exception to test
.java.lang.UnsupportedClassVersionError:The exception to test
        at jcpp.lang.UnsupportedClassVersionErrorTest.testWrite(UnsupportedClassVersionErrorTest.java:27)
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
java.lang.UnsupportedClassVersionError:This is the cause
        at jcpp.lang.UnsupportedClassVersionErrorTest.testWrite(UnsupportedClassVersionErrorTest.java:26)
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
java.lang.UnsupportedClassVersionError:The exception to test
.java.lang.UnsupportedOperationException:The exception to test
        at jcpp.lang.UnsupportedOperationExceptionTest.testWrite(UnsupportedOperationExceptionTest.java:27)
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
java.lang.UnsupportedOperationException:This is the cause
        at jcpp.lang.UnsupportedOperationExceptionTest.testWrite(UnsupportedOperationExceptionTest.java:26)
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
java.lang.UnsupportedOperationException:The exception to test
.java.lang.VerifyError:The exception to test
        at jcpp.lang.VerifyErrorTest.testWrite(VerifyErrorTest.java:27)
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
java.lang.VerifyError:This is the cause
        at jcpp.lang.VerifyErrorTest.testWrite(VerifyErrorTest.java:26)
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
java.lang.VerifyError:The exception to test
.java.lang.reflect.InvocationTargetException:The exception to test
        at jcpp.lang.reflect.InvocationTargetExceptionTest.testWrite(InvocationTargetExceptionTest.java:28)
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
java.lang.reflect.InvocationTargetException:The exception to test
.
java.lang.reflect.MalformedParameterizedTypeException:
        at jcpp.lang.reflect.MalformedParameterizedTypeExceptionTest.testWrite(MalformedParameterizedTypeExceptionTest.java:28)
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
java.lang.reflect.MalformedParameterizedTypeException:
        at jcpp.lang.reflect.MalformedParameterizedTypeExceptionTest.testWrite(MalformedParameterizedTypeExceptionTest.java:27)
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
java.lang.reflect.MalformedParameterizedTypeException:
.java.lang.reflect.UndeclaredThrowableException:The exception to test
        at jcpp.lang.reflect.UndeclaredThrowableExceptionTest.testWrite(UndeclaredThrowableExceptionTest.java:28)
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
java.lang.reflect.UndeclaredThrowableException:The exception to test
.java.util.ConcurrentModificationException:The exception to test
        at jcpp.util.ConcurrentModificationExceptionTest.testWrite(ConcurrentModificationExceptionTest.java:28)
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
java.util.ConcurrentModificationException:This is the cause
        at jcpp.util.ConcurrentModificationExceptionTest.testWrite(ConcurrentModificationExceptionTest.java:27)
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
java.util.ConcurrentModificationException:The exception to test
.java.util.NoSuchElementException:The exception to test
        at jcpp.util.NoSuchElementExceptionTest.testWrite(NoSuchElementExceptionTest.java:28)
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
java.util.NoSuchElementException:This is the cause
        at jcpp.util.NoSuchElementExceptionTest.testWrite(NoSuchElementExceptionTest.java:27)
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
java.util.NoSuchElementException:The exception to test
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
java.util.concurrent.BrokenBarrierException:This is the cause
        at jcpp.util.concurrent.BrokenBarrierExceptionTest.testWrite(BrokenBarrierExceptionTest.java:28)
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
java.util.concurrent.BrokenBarrierException:The exception to test
.java.util.concurrent.CancellationException:The exception to test
        at jcpp.util.concurrent.CancellationExceptionTest.testWrite(CancellationExceptionTest.java:29)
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
java.util.concurrent.CancellationException:This is the cause
        at jcpp.util.concurrent.CancellationExceptionTest.testWrite(CancellationExceptionTest.java:28)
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
java.util.concurrent.CancellationException:The exception to test
.java.util.concurrent.ExecutionException:The exception to test
        at jcpp.util.concurrent.ExecutionExceptionTest.testWrite(ExecutionExceptionTest.java:29)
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
java.util.concurrent.ExecutionException:This is the cause
        at jcpp.util.concurrent.ExecutionExceptionTest.testWrite(ExecutionExceptionTest.java:28)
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
java.util.concurrent.ExecutionException:The exception to test
.Testing thread pool : future created == java.util.concurrent.FutureTask@81113104
Testing thread pool : future created == java.util.concurrent.FutureTask@81113632
Testing thread pool : future created == java.util.concurrent.FutureTask@81114160
Testing thread pool : future created == java.util.concurrent.FutureTask@81114688
Testing thread pool : future created == java.util.concurrent.FutureTask@81115216
Testing thread pool : submit finished.
Testing thread pool : waiting for future java.util.concurrent.FutureTask@81113104
Thread[pool-0-thread-0,5] : calling callable.
Testing thread pool : waiting for future java.util.concurrent.FutureTask@81113632
Thread[pool-0-thread-1,5] : calling callable.
Thread[pool-0-thread-2,5] : calling callable.
Testing thread pool : waiting for future java.util.concurrent.FutureTask@81114160
Thread[pool-0-thread-3,5] : calling callable.
Thread[pool-0-thread-4,5] : calling callable.
Testing thread pool : waiting for future java.util.concurrent.FutureTask@81114688
Testing thread pool : waiting for future java.util.concurrent.FutureTask@81115216
Testing thread pool : test finished!
Testing scheduled thread pool : submit finished.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
Thread[pool-1-thread-0,5] : calling runnable.
.java.util.concurrent.RejectedExecutionException:The exception to test
        at jcpp.util.concurrent.RejectedExecutionExceptionTest.testWrite(RejectedExecutionExceptionTest.java:29)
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
java.util.concurrent.RejectedExecutionException:This is the cause
        at jcpp.util.concurrent.RejectedExecutionExceptionTest.testWrite(RejectedExecutionExceptionTest.java:28)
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
java.util.concurrent.RejectedExecutionException:The exception to test
........Thread[Thread id=8,5]: adding value ==1
Thread[Thread id=9,5]: adding value ==2
Thread[Thread id=10,5]: adding value ==3
Thread[Thread id=8,5]: adding value ==4
Thread[Thread id=11,5]: adding value ==5
Thread[Thread id=12,5]: adding value ==6
Thread[Thread id=9,5]: adding value ==7
Thread[Thread id=10,5]: adding value ==8
Thread[Thread id=8,5]: adding value ==9
Thread[Thread id=11,5]: adding value ==10
Thread[Thread id=12,5]: adding value ==11
Thread[Thread id=9,5]: adding value ==12
Thread[Thread id=10,5]: adding value ==13
Thread[Thread id=8,5]: adding value ==14
Thread[Thread id=11,5]: adding value ==15
Thread[Thread id=12,5]: adding value ==16
Thread[Thread id=9,5]: adding value ==17
Thread[Thread id=10,5]: adding value ==18
Thread[Thread id=8,5]: adding value ==19
Thread[Thread id=8,5]: adding value ==24
Thread[Thread id=12,5]: adding value ==21
Thread[Thread id=9,5]: adding value ==22
Thread[Thread id=9,5]: adding value ==27
Thread[Thread id=11,5]: adding value ==20
Thread[Thread id=8,5]: adding value ==25
Thread[Thread id=12,5]: adding value ==26
Thread[Thread id=10,5]: adding value ==23
Thread[Thread id=9,5]: adding value ==28
Thread[Thread id=11,5]: adding value ==29
Thread[Thread id=8,5]: adding value ==30
Thread[Thread id=12,5]: adding value ==31
Thread[Thread id=12,5]: adding value ==36
Thread[Thread id=12,5]: adding value ==37
Thread[Thread id=12,5]: adding value ==38
Thread[Thread id=12,5]: adding value ==39
Thread[Thread id=10,5]: adding value ==32
Thread[Thread id=9,5]: adding value ==33
Thread[Thread id=9,5]: adding value ==42
Thread[Thread id=9,5]: adding value ==43
Thread[Thread id=9,5]: adding value ==44
Thread[Thread id=10,5]: adding value ==41
Thread[Thread id=10,5]: adding value ==46
Thread[Thread id=8,5]: adding value ==35
Thread[Thread id=12,5]: adding value ==40
Thread[Thread id=9,5]: adding value ==45
Thread[Thread id=11,5]: adding value ==34
Thread[Thread id=11,5]: adding value ==51
Thread[Thread id=11,5]: adding value ==52
Thread[Thread id=12,5]: adding value ==49
Thread[Thread id=12,5]: adding value ==54
Thread[Thread id=10,5]: adding value ==47
Thread[Thread id=8,5]: adding value ==48
Thread[Thread id=11,5]: adding value ==53
Thread[Thread id=9,5]: adding value ==50
Thread[Thread id=12,5]: adding value ==55
Thread[Thread id=10,5]: adding value ==56
Thread[Thread id=8,5]: adding value ==57
Thread[Thread id=11,5]: adding value ==58
Thread[Thread id=9,5]: adding value ==59
Thread[Thread id=12,5]: adding value ==60
Thread[Thread id=10,5]: adding value ==61
Thread[Thread id=8,5]: adding value ==62
Thread[Thread id=11,5]: adding value ==63
Thread[Thread id=9,5]: adding value ==64
Thread[Thread id=12,5]: adding value ==65
Thread[Thread id=10,5]: adding value ==66
Thread[Thread id=8,5]: adding value ==67
Thread[Thread id=11,5]: adding value ==68
Thread[Thread id=9,5]: adding value ==69
Thread[Thread id=12,5]: adding value ==70
Thread[Thread id=10,5]: adding value ==71
Thread[Thread id=8,5]: adding value ==72
Thread[Thread id=11,5]: adding value ==73
Thread[Thread id=9,5]: adding value ==74
Thread[Thread id=12,5]: adding value ==75
Thread[Thread id=10,5]: adding value ==76
Thread[Thread id=8,5]: adding value ==77
Thread[Thread id=11,5]: adding value ==78
Thread[Thread id=9,5]: adding value ==79
Thread[Thread id=12,5]: adding value ==80
Thread[Thread id=10,5]: adding value ==81
Thread[Thread id=8,5]: adding value ==82
Thread[Thread id=11,5]: adding value ==83
Thread[Thread id=9,5]: adding value ==84
Thread[Thread id=12,5]: adding value ==85
Thread[Thread id=10,5]: adding value ==86
Thread[Thread id=8,5]: adding value ==87
Thread[Thread id=11,5]: adding value ==88
Thread[Thread id=9,5]: adding value ==89
Thread[Thread id=10,5]: adding value ==90
Thread[Thread id=10,5]: adding value ==93
Thread[Thread id=10,5]: adding value ==94
Thread[Thread id=10,5]: adding value ==95
Thread[Thread id=11,5]: adding value ==92
Thread[Thread id=11,5]: adding value ==96
Thread[Thread id=11,5]: adding value ==97
Thread[Thread id=11,5]: adding value ==98
Thread[Thread id=8,5]: adding value ==91
Thread[Thread id=8,5]: adding value ==99
Thread[Thread id=8,5]: adding value ==100
.Thread[Thread id=13,5]: before RDV
Thread[Thread id=14,5]: before RDV
Thread[Thread id=15,5]: before RDV
Thread[Thread id=16,5]: before RDV
Thread[Main Thread,5]: main thread waiting RDV
Thread[Thread id=17,5]: before RDV
Thread[Thread id=16,5]: after RDV
Thread[Thread id=17,5]: after RDV
Thread[Main Thread,5]: main thread RDV succeeded!
Thread[Thread id=13,5]: after RDV
Thread[Thread id=14,5]: after RDV
Thread[Thread id=15,5]: after RDV
Thread[Thread id=16,5]: read locking
Thread[Thread id=17,5]: read locking
Thread[Thread id=13,5]: waiting EOL
Thread[Thread id=13,5]: read locking
Thread[Thread id=14,5]: read locking
Thread[Thread id=15,5]: read locking
Thread[Thread id=16,5]: before write locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=13,5]: before write locking
Thread[Thread id=14,5]: before write locking
Thread[Thread id=15,5]: before write locking
Thread[Thread id=16,5]: write locked
Thread[Thread id=15,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=15,5]: read locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=13,5]: read locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=16,5]: read locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=17,5]: read locking
Thread[Thread id=13,5]: before write locking
Thread[Thread id=15,5]: before write locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=16,5]: before write locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=14,5]: read locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=16,5]: write locked
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=17,5]: before write locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=16,5]: read locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=16,5]: before write locking
Thread[Thread id=13,5]: before write locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=17,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=14,5]: read locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=16,5]: write locked
Thread[Thread id=17,5]: read locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=14,5]: before write locking
Thread[Thread id=15,5]: before write locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=17,5]: before write locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=16,5]: read locking
Thread[Thread id=13,5]: read locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=16,5]: before write locking
Thread[Thread id=13,5]: before write locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=14,5]: read locking
Thread[Thread id=16,5]: write locked
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=15,5]: read locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=17,5]: read locking
Thread[Thread id=15,5]: before write locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=16,5]: read locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=14,5]: write locked
Thread[Thread id=16,5]: before write locking
Thread[Thread id=15,5]: read locking
Thread[Thread id=13,5]: before write locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=17,5]: write locked
Thread[Thread id=14,5]: read locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=16,5]: write locked
Thread[Thread id=17,5]: read locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=13,5]: write locked
Thread[Thread id=16,5]: read locking
Thread[Thread id=14,5]: before write locking
Thread[Thread id=15,5]: before write locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=16,5]: before write locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=16,5]: write locked
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=14,5]: read locking
Thread[Thread id=16,5]: read locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=16,5]: before write locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=13,5]: read locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=14,5]: write locked
Thread[Thread id=17,5]: read locking
Thread[Thread id=13,5]: before write locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=16,5]: write locked
Thread[Thread id=15,5]: before write locking
Thread[Thread id=14,5]: read locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=15,5]: write locked
Thread[Thread id=16,5]: read locking
Thread[Thread id=13,5]: read locking
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=17,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=13,5]: before write locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=16,5]: before write locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=17,5]: read locking
Thread[Thread id=16,5]: write locked
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=13,5]: write locked
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=14,5]: read locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=15,5]: before write locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=16,5]: read locking
Thread[Thread id=14,5]: before write locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=15,5]: write locked
Thread[Thread id=16,5]: before write locking
Thread[Thread id=17,5]: read locking
Thread[Thread id=14,5]: read locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=16,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=13,5]: read locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=15,5]: before write locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=16,5]: read locking
Thread[Thread id=14,5]: read locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=13,5]: write locked
Thread[Thread id=16,5]: before write locking
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=17,5]: read locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=16,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=13,5]: read locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=14,5]: write locked
Thread[Thread id=17,5]: before write locking
Thread[Thread id=16,5]: read locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=15,5]: before write locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=14,5]: read locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=16,5]: before write locking
Thread[Thread id=14,5]: before write locking
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=13,5]: write locked
Thread[Thread id=17,5]: read locking
Thread[Thread id=15,5]: read locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=14,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=15,5]: before write locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=16,5]: write locked
Thread[Thread id=14,5]: read locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=17,5]: write locked
Thread[Thread id=16,5]: read locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=16,5]: before write locking
Thread[Thread id=14,5]: before write locking
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=17,5]: read locking
Thread[Thread id=16,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=17,5]: write locked
Thread[Thread id=16,5]: read locking
Thread[Thread id=14,5]: read locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=17,5]: read locking
Thread[Thread id=16,5]: before write locking
Thread[Thread id=14,5]: before write locking
Thread[Thread id=15,5]: before write locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=17,5]: before write locking
Thread[Thread id=16,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=16,5]: read locking
Thread[Thread id=17,5]: read locking
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=13,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=16,5]: before write locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=14,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=16,5]: write locked
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=14,5]: read locking
Thread[Thread id=16,5]: read locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=15,5]: before write locking
Thread[Thread id=16,5]: before write locking
Thread[Thread id=17,5]: read locking
Thread[Thread id=13,5]: read locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=14,5]: read locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=16,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=17,5]: read locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=14,5]: write locked
Thread[Thread id=16,5]: read locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=17,5]: before write locking
Thread[Thread id=15,5]: before write locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=16,5]: before write locking
Thread[Thread id=14,5]: read locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=17,5]: read locking
Thread[Thread id=16,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=14,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=16,5]: read locking
Thread[Thread id=13,5]: before write locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=15,5]: before write locking
Thread[Thread id=16,5]: before write locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=14,5]: read locking
Thread[Thread id=16,5]: write locked
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=17,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=16,5]: read locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=15,5]: write locked
Thread[Thread id=14,5]: before write locking
Thread[Thread id=17,5]: read locking
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=16,5]: before write locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=16,5]: write locked
Thread[Thread id=14,5]: read locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=15,5]: before write locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=16,5]: read locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=16,5]: before write locking
Thread[Thread id=14,5]: before write locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=15,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=17,5]: read locking
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=16,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=14,5]: write locked
Thread[Thread id=13,5]: before write locking
Thread[Thread id=16,5]: read locking
Thread[Thread id=15,5]: before write locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=17,5]: write locked
Thread[Thread id=14,5]: read locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=16,5]: before write locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=17,5]: read locking
Thread[Thread id=15,5]: read locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=14,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=15,5]: before write locking
Thread[Thread id=16,5]: write locked
Thread[Thread id=14,5]: read locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=17,5]: write locked
Thread[Thread id=16,5]: read locking
Thread[Thread id=14,5]: before write locking
Thread[Thread id=13,5]: before write locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=15,5]: write locked
Thread[Thread id=17,5]: read locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=17,5]: before write locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=16,5]: before write locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=13,5]: read locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=16,5]: write locked
Thread[Thread id=14,5]: read locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=15,5]: before write locking
Thread[Thread id=16,5]: read locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=13,5]: write locked
Thread[Thread id=17,5]: read locking
Thread[Thread id=16,5]: before write locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=16,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=14,5]: read locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=17,5]: write locked
Thread[Thread id=16,5]: read locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=15,5]: before write locking
Thread[Thread id=17,5]: read locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=17,5]: before write locking
Thread[Thread id=16,5]: before write locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=14,5]: read locking
Thread[Thread id=16,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=16,5]: read locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=16,5]: before write locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=15,5]: before write locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=17,5]: read locking
Thread[Thread id=14,5]: read locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=16,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=14,5]: before write locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=15,5]: write locked
Thread[Thread id=16,5]: read locking
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=13,5]: write locked
Thread[Thread id=17,5]: read locking
Thread[Thread id=16,5]: before write locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=15,5]: before write locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=16,5]: write locked
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=14,5]: read locking
Thread[Thread id=16,5]: read locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=16,5]: before write locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=17,5]: read locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=16,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=14,5]: write locked
Thread[Thread id=15,5]: before write locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=16,5]: read locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=14,5]: read locking
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=13,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=16,5]: before write locking
Thread[Thread id=14,5]: before write locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=15,5]: before write locking
Thread[Thread id=16,5]: write locked
Thread[Thread id=17,5]: read locking
Thread[Thread id=14,5]: read locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=15,5]: write locked
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=16,5]: read locking
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=13,5]: read locking
Thread[Thread id=16,5]: before write locking
Thread[Thread id=15,5]: read locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=15,5]: before write locking
Thread[Thread id=13,5]: before write locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=14,5]: read locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=16,5]: write locked
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=17,5]: read locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=16,5]: read locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=17,5]: before write locking
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=16,5]: before write locking
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=14,5]: read locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=14,5]: before write locking
Thread[Thread id=16,5]: write locked
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=17,5]: read locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=16,5]: read locking
Thread[Thread id=13,5]: read locking
Thread[Thread id=14,5]: write locked
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=17,5]: before write locking
Thread[Thread id=15,5]: before write locking
Thread[Thread id=16,5]: before write locking
Thread[Thread id=14,5]: read locking
Thread[Thread id=13,5]: write locked
Thread[Thread id=14,5]: before write locking
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=16,5]: write locked
Thread[Thread id=13,5]: read locking
Thread[Thread id=16,5]: write unlocked!
Thread[Thread id=14,5]: write locked
Thread[Thread id=14,5]: write unlocked!
Thread[Thread id=13,5]: before write locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=13,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=13,5]: write unlocked!
Thread[Thread id=17,5]: write locked
Thread[Thread id=15,5]: read locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=15,5]: before write locking
Thread[Thread id=17,5]: read locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=17,5]: before write locking
Thread[Thread id=15,5]: read locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=15,5]: before write locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=15,5]: write locked
Thread[Thread id=17,5]: read locking
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=17,5]: before write locking
Thread[Thread id=15,5]: read locking
Thread[Thread id=17,5]: write locked
Thread[Thread id=15,5]: before write locking
Thread[Thread id=17,5]: write unlocked!
Thread[Thread id=15,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=15,5]: read locking
Thread[Thread id=15,5]: before write locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=15,5]: read locking
Thread[Thread id=15,5]: before write locking
Thread[Thread id=15,5]: write locked
Thread[Thread id=15,5]: write unlocked!
Thread[Thread id=14,5]: waiting EOL
Thread[Thread id=15,5]: waiting EOL
Thread[Thread id=16,5]: waiting EOL
Thread[Thread id=17,5]: waiting EOL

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
5=class java.lang.String
Call [288]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [289]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [290]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [291]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [292]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [293]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [294]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [295]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [296]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [297]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [298]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [299]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [300]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [301]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [302]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [303]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [304]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [305]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [306]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [307]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [308]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [309]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [310]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [311]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [312]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [313]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [314]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [315]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [316]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [317]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [318]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [319]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [320]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [321]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [322]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [323]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [324]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [325]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [326]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [327]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [328]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [329]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [330]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [331]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [332]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [333]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [334]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [335]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [336]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [337]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [338]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [339]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [340]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [341]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [342]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [343]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [344]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [345]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [346]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [347]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [348]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [349]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [350]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [351]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [352]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [353]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [354]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [355]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [356]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [357]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [358]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [359]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [360]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [361]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [362]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [363]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [364]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [365]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [366]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [367]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [368]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [369]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [370]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [371]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [372]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [373]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [374]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [375]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [376]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [377]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [378]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [379]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [380]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [381]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [382]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [383]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [384]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [385]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [386]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [387]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [388]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [389]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [390]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [391]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [392]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [393]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [394]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [395]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [396]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [397]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [398]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [399]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [400]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [401]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [402]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [403]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [404]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [405]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [406]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [407]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [408]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [409]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [410]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [411]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [412]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [413]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [414]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [415]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [416]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [417]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [418]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [419]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [420]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [421]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [422]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [423]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [424]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [425]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [426]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [427]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [428]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [429]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [430]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [431]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [432]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [433]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [434]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [435]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [436]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [437]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [438]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [439]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [440]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [441]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [442]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [443]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [444]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [445]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [446]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [447]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [448]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [449]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [450]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [451]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [452]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [453]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [454]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [455]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [456]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [457]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [458]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [459]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [460]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [461]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [462]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [463]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [464]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [465]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [466]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [467]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [468]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [469]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [470]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [471]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [472]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [473]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [474]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [475]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [476]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [477]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [478]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [479]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [480]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [481]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [482]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [483]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [484]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [485]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [486]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [487]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [488]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [489]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [490]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [491]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [492]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [493]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [494]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [495]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [496]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [497]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [498]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [499]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [500]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [501]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [502]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [503]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [504]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [505]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [506]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [507]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [508]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [509]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [510]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [511]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [512]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [513]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [514]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [515]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [516]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [517]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [518]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [519]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [520]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [521]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [522]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [523]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [524]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [525]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [526]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [527]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [528]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [529]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [530]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [531]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [532]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [533]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [534]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [535]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [536]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [537]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [538]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [539]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [540]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [541]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [542]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [543]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [544]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [545]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [546]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [547]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [548]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [549]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [550]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [551]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [552]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [553]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [554]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [555]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [556]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [557]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [558]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [559]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [560]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [561]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [562]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [563]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [564]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [565]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [566]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [567]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [568]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [569]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [570]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [571]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [572]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [573]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [574]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [575]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [576]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [577]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [578]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [579]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [580]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [581]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [582]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [583]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [584]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [585]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [586]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [587]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [588]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [589]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [590]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [591]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [592]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [593]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [594]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [595]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [596]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [597]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [598]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [599]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [600]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [601]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [602]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [603]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [604]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [605]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [606]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [607]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [608]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [609]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [610]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [611]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [612]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [613]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [614]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [615]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [616]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [617]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [618]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [619]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [620]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [621]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [622]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [623]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [624]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [625]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [626]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [627]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [628]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [629]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [630]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [631]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [632]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [633]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [634]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [635]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [636]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [637]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [638]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [639]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [640]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [641]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [642]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [643]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [644]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [645]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [646]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [647]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [648]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [649]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [650]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [651]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [652]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [653]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [654]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [655]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [656]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [657]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [658]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [659]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [660]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [661]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [662]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [663]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [664]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [665]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [666]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [667]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [668]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [669]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [670]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [671]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [672]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [673]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [674]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [675]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [676]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [677]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [678]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [679]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [680]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [681]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [682]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [683]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [684]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [685]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [686]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [687]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [688]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [689]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [690]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [691]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [692]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [693]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [694]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [695]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [696]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [697]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [698]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [699]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [700]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [701]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [702]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [703]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [704]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [705]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [706]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [707]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [708]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [709]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [710]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [711]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [712]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [713]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [714]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [715]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [716]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [717]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [718]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [719]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [720]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [721]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [722]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [723]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [724]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [725]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [726]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [727]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [728]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [729]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [730]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [731]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [732]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [733]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [734]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [735]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [736]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [737]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [738]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [739]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [740]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [741]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [742]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [743]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [744]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [745]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [746]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [747]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [748]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [749]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [750]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [751]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [752]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [753]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [754]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [755]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [756]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [757]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [758]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [759]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [760]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [761]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [762]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [763]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [764]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [765]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [766]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [767]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [768]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [769]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [770]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [771]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [772]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [773]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [774]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [775]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [776]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [777]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [778]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [779]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [780]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [781]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [782]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [783]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [784]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [785]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [786]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [787]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [788]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [789]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [790]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [791]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [792]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [793]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [794]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [795]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [796]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [797]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [798]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [799]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [800]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [801]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [802]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [803]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [804]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [805]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [806]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [807]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [808]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [809]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [810]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [811]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [812]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [813]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [814]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [815]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [816]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [817]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [818]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [819]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [820]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [821]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [822]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [823]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [824]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [825]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [826]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [827]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [828]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [829]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [830]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [831]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [832]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [833]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [834]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [835]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [836]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [837]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [838]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [839]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [840]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [841]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [842]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [843]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [844]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [845]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [846]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [847]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [848]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [849]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [850]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [851]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [852]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [853]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [854]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [855]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [856]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [857]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [858]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [859]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [860]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [861]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [862]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [863]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [864]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [865]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [866]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [867]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [868]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [869]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [870]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [871]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [872]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [873]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [874]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [875]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [876]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [877]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [878]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [879]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [880]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [881]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [882]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [883]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [884]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [885]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [886]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [887]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [888]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [889]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [890]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [891]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [892]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [893]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [894]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [895]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [896]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [897]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [898]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [899]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [900]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [901]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [902]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [903]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [904]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [905]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [906]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [907]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [908]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [909]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [910]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [911]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [912]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [913]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [914]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [915]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [916]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [917]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [918]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [919]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [920]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [921]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [922]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [923]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [924]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [925]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [926]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [927]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [928]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [929]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [930]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [931]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [932]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [933]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [934]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [935]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [936]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [937]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [938]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [939]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [940]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [941]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [942]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [943]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [944]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [945]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [946]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [947]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [948]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [949]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [950]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [951]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [952]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [953]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [954]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [955]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [956]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [957]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [958]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [959]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [960]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [961]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [962]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [963]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [964]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [965]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [966]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [967]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [968]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [969]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [970]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [971]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [972]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [973]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [974]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [975]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [976]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [977]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [978]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [979]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [980]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [981]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [982]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [983]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [984]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [985]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [986]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [987]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [988]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [989]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [990]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [991]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [992]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [993]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [994]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [995]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [996]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [997]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [998]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
Call [999]:
[Ljava.lang.String;
0=jcpp.rmi.server.connection.IGCClient
0=class java.lang.String
1=jcpp.rmi.server.IRemoteSample
1=class java.lang.String
2=jcpp.rmi.server.connection.IGC
2=class java.lang.String
3=jcpp.rmi.server.connection.IServer
3=class java.lang.String
4=jcpp.rmi.server.connection.invocation.IInvocationQueue
4=class java.lang.String
5=jcpp.rmi.server.connection.IRegistry
5=class java.lang.String
RemoteObject->getClass()->getName()==jcpp.rmi.server.IRemoteSampleProxy
RemoteObject==Proxy[InvocationHandler:Proxy[ObjectPointer[EndPoint[Address[toto:9876]:site1][Id:jcpp.rmi.server.IRemoteSample]], Interfaces[jcpp.rmi.server.IRemoteSample]]][Interfaces:jcpp.rmi.server.IRemoteSample,]
SampleObject==bool1=true
byte1=1
c1=c
d1=1
f1=2
l1=3
s1=4
i1=5
rs=Proxy[InvocationHandler:Proxy[ObjectPointer[EndPoint[Address[toto:9876]:site1][Id:jcpp.rmi.server.IRemoteSample]], Interfaces[jcpp.rmi.server.IRemoteSample]]][Interfaces:jcpp.rmi.server.IRemoteSample,]

RemoteSample->getRemoteSample()==Proxy[InvocationHandler:Proxy[ObjectPointer[EndPoint[Address[toto:9876]:site1][Id:jcpp.rmi.server.IRemoteSample]], Interfaces[jcpp.rmi.server.IRemoteSample]]][Interfaces:jcpp.rmi.server.IRemoteSample,]
RemoteSampleObject==Proxy[InvocationHandler:Proxy[ObjectPointer[EndPoint[Address[toto:9876]:site1][Id:jcpp.rmi.server.IRemoteSample]], Interfaces[jcpp.rmi.server.IRemoteSample]]][Interfaces:jcpp.rmi.server.IRemoteSample,]
SampleObject->getRemoteSample()->getRemoteSample()==Proxy[InvocationHandler:Proxy[ObjectPointer[EndPoint[Address[toto:9876]:site1][Id:jcpp.rmi.server.IRemoteSample]], Interfaces[jcpp.rmi.server.IRemoteSample]]][Interfaces:jcpp.rmi.server.IRemoteSample,]
check with pointer as param worked.
SampleObject->getRemoteSample()->getClass()==class jcpp.rmi.server.IRemoteSampleProxy
SampleObject->getRemoteSample()->getRemoteSample()==class jcpp.rmi.server.RemoteSample
RemoteSample()->getSampleObject()==bool1=true
byte1=1
c1=c
d1=1
f1=2
l1=3
s1=4
i1=5
rs=Proxy[InvocationHandler:Proxy[ObjectPointer[EndPoint[Address[toto:9876]:site1][Id:jcpp.rmi.server.IRemoteSample]], Interfaces[jcpp.rmi.server.IRemoteSample]]][Interfaces:jcpp.rmi.server.IRemoteSample,]

Calling checkCallback

```

#### jaxp-tests

This project tests the jaxp project. For the moment, the coverage is very simple.

Here is a test run:

```
TODO
```

