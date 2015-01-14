The only executable of JCPP project. It works like the 'java' executable provided by the JDK.
It takes as input the following:

   * a set of file path, class path, which are the libraries that define classes
   * the class name to load
   * the arguments to pass to the JCPP static main

and invokes the JCPP static method by executing the following steps:

   * creation of a JURLClassLoader using the classpath
   * loading the JClass from the classloader using the passed class name
   * find the static main method from the previous class
   * invokes the previous method passing to it the arguments read from the command line

This project uses the CLI project in order to parse the arguments and have a very nice help !


