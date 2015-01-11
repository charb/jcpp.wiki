1. C++ parsers and compilers are very hard to use, code review, ... Using Java CDT to parse .h/.cpp before compiling is much easier.

2. Maven very rich and powerful build system and Nar plugin allow us to handle C/C++ project
       * Easy way to add include/source files
       * Use of powerful dependencies declaration
       * Mix of Java projects and C++ projects


3. Use pre/post compilation of Maven lifecycle to add extra features:
       * Patch the headers to remove a macro
       * Patch the source code to add extra code in order to implement Garbage Collection and Reflection