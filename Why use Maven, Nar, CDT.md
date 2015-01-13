# **Maven & Nar**

Maven is very rich and powerful build system and [Nar Maven Plugin](https://github.com/maven-nar/nar-maven-plugin) allows us to handle C/C++ project in the same way than Java projects

   * Easy way to add include/source files
   * Use of powerful dependencies declaration
   * Mix of Java projects and C++ projects

# **CDT**

JCPP needs to parse C++ code and update it for different reasons (macro removal, add GC code, ...) 
All C++ parsers written in C++ are very hard to use, code review. [CDT](https://github.com/eclipse/cdt) is a very powerful and easy parser written in Java, and used by Eclipse. As it is developed in Java, it matches perfectly with Maven and Nar!

# **Maven project lifecycle**

Nar is used to compile C++ code using native OS compilers and linkers, so JCPP doesn't compile the code !

JCPP uses Maven ability to change the lifecycle of the project by adding pre and post compilation steps to achieve the following:
    * Before compilation, source files are moved parsed and updated
    * Compilation is launched using the new code source
    * After compilation, include files are parsed and updated. The new generated ones will be zipped by Nar.

