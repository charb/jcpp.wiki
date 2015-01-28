As there is a Windows implementation, there is also a native implementation of the native API for the unix family, native-unix.

Similarly, the project is only compiled on unix as it uses native OS libraries. 

In order to do that, JCPP uses the profile mechanism of Maven.

Unit tests are written to cover the unix implementation.

Supported unix types are:

   * SunOS
   * Linux
   * AIX

