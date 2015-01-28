C++ is not an interpreted language. That means that once it is compiled, if there is nothing in the code that we explicitly added in order to allow us on runtime to introspect the classes then it is almost impossible to do it afterward.

That being said, the only way to do introspection is to explicitly add some code before compile time that will allow us to do so, and this page will explain how JCPP does it.

#### **jcpp::lang::reflect::JClass**

As described in other pages, every class/object allows us to get its JClass. The JClass will contain like in Java all the informations needed to: 
 
  * get the name of the class
  * list all its constructors
  * list all its fields
  * list all its methods

In order to have what we just described, for every class there is class extending JClass that will contain the needed informations. Here is a sample:

```
class JCPP_EXPORT JProxyClass : public jcpp::lang::JClass{
    protected:
        static JObject** staticAdrInvocationHandler(JObject* obj);
    public:
        JProxyClass();

        virtual void initialize();

        virtual jcpp::lang::JClass* getSuperclass();
};
```

That means that all the needed informations that should be provided during introspection should be filled in this class.


#### **jcpp::lang::reflect::JField**

Like in Java, JField represents a field of a class. For every field in a class, there should be a JField instance added to the corresponding JClass with the following characteristics:

   * the name of the field
   * the type of the field
   * static methods that will allow to access the field on runtime
   * the visibility of the field

Here is an example of code adding a field in the initialize method of JClass:

```
JField* jField = new JField(new JString("buf"),jcpp::lang::JPrimitiveCharArray::getClazz(),this,staticGetbuf,staticSetbuf,adrbuf);
jField->setProtected();
addField(jField);
```

#### **jcpp::lang::reflect::JConstructor**

JConstructor represents a constructor method. It has the following characteristics:

   * the return type, which is the class type containing the constructor
   * the arguments type
   * a static method that will be called to call the constructor on runtime
   * the visibility

Here is an example of code adding a constructor in the initialize method of JClass:

```
JConstructor* cons0 = addConstructor(new JConstructor(JBlockDataOutputStream::getClazz(), JModifier::PUBLIC, createJBlockDataOutputStream0));
cons0->addParameterType(jcpp::io::JOutputStream::getClazz());
cons0->setPublic();
```


#### **jcpp::lang::reflect::JMethod**

JMethod represents a method and it has almost the same characteristics than JConstructor:

   * the method name
   * the return type
   * the arguments type
   * a static method that will be called to call the method on runtime
   * the visibility

Here is an example of code adding a method in the initialize method of JClass:

```
JMethod* m0=addMethod(new JMethod(new JString("writeInts"),this,JPrimitiveVoid::getClazz(),invokewriteInts));
m0->addParameterType(jcpp::lang::JPrimitiveIntArray::getClazz());
m0->addParameterType(JPrimitiveInt::getClazz());
m0->addParameterType(JPrimitiveInt::getClazz());			
m0->setProtected();
```

#### **jcpp::lang::reflect::JPackage**

JPackage is described here because of its importance. In Java there is a way to list all classes contained in a Jar by opening the Jar and traversing the folders. In C++ there is no such way for libraries.

That's why JPackage is introduced. It will allow us to traverse all the virtual folders of the libraries and list all defined classes.

#### **Automatic generation **

Before the compilation, a Maven plugin will parse the code source using CDT and generate the described JClass, JField, JConstructor, ...

Here is the plugin usage:

```
<build>
	<plugins>
		<plugin>
			<groupId>charb.jcpp.build.pre.mavenplugin</groupId>
			<artifactId>pre-mavenplugin</artifactId>
			<executions>
				<execution>
					<id>process-sources</id>
					<goals>
						<goal>pre-compilation</goal>
						<goal>post-compilation</goal>
					</goals>
					<configuration>
						<addGcCode>false</addGcCode>
						<addReflectionCode>true</addReflectionCode>
					</configuration>
				</execution>
			</executions>
		</plugin>
	</plugins>
</build>
```

You can use some Java annotations like that will be used by the CDT parser in order to configure the generated introspections classes. Here are the possible annotations:

   * **@Class** allows to configure the canonical name, simple name

```
// @Class(canonicalName="java.lang.StackOverflowError", simpleName="StackOverflowError");
class JCPP_EXPORT JStackOverflowError : public JVirtualMachineError {
...
}
``` 

   * *@IgnoreReflection* allows to skip the reflection generation for the following class

```
// @IgnoreReflection()
class JCPP_EXPORT JProxy : public JObject{
...
}
```

If you deactivate the generation, then you have to manually write all the needed classes JClass, JField, ... which we do in some objects of jcpp::lang package.




* We can either implement all that manually or generate it using Maven plugin/CDT