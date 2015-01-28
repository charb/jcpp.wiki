This project internally uses CDT to parse C++ code source and provides a very simple API that:

   * allows traversing of classes, methods, fields, ...

   * allows to insert/update/delete the parsed code source

These features are developed in such a way that the API is easy and simple enough so that the Maven plugins using it won't see all the complexity behind CDT.