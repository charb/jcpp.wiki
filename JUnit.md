JCPP version of [JUNIT](http://junit.org/). It is used by all the test projects, except the native test project. 

For the moment, defining tests using annotations is not implemented as annotations are not completely implemented in JCPP. The only way to define test is by extending JTestCase or JTestSuite and by overriding some methods.

Here are some example:

```
   class JCPP_EXPORT JCPPTestSuite : public JTestSuite{
    public:
        JCPPTestSuite();

        static JClass* getClazz();

        static JCPPTestSuite* suite();

        virtual ~JCPPTestSuite();
    };

    class JCPP_EXPORT JAbstractTest : public JTestCase{
    protected:
    	JFile* createOutputFile(JClass* c);
    	JFile* createOutputFile(JClass* c,JString* name);
        JAbstractTest(JClass* _class,JString* name);

    public:

        static JClass* getClazz();

        virtual ~JAbstractTest();
    };
```
