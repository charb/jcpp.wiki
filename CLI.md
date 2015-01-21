JCPP version of [Apache CLI](http://commons.apache.org/proper/commons-cli/)

It is used by jcpp-exe to parse the command lines. Here is an example:

```
        JCommandLineParser* parser = new JDefaultParser();
        JOptions* options = new JOptions();
        options->addOption(JOption::builder(new JString("classpath"))
                                             ->longOpt(new JString("classpath"))
                                             ->argName(new JString("classpath"))
                                             ->desc(new JString(" class search path of libraries" ))
                                             ->valueSeparator(';')
                                             ->hasArgs()
                                             ->build());
        options->addOption(JOption::builder(new JString("classname"))
                                             ->longOpt(new JString("classname"))
                                             ->argName(new JString("classname"))
                                             ->desc(new JString(" main class name" ))
                                             ->hasArg(true)
                                             ->build());
        options->addOption(new JString("help"),false,new JString(" print this help" ));
        options->addOption(JOption::builder(new JString("D"))
                                             ->argName(new JString("name=value"))
                                             ->numberOfArgs(2)
                                             ->valueSeparator()
                                             ->desc(new JString(" set a system property"))
                                             ->build());

        JPrimitiveObjectArray* arguments=new JPrimitiveObjectArray(JString::getClazz(),argc-1);
        for (jint i=0;i<arguments->size();i++){
            arguments->set(i,new JString(argv[i+1]));
        }
        JCommandLine* line = parser->parse(options, arguments);

        //setting system property
        JMap* properties=line->getOptionProperties(new JString("D"));
        if (properties!=null){
            JIterator* it=properties->keySet()->iterator();
            while (it->hasNext()){
                JString* key=dynamic_cast<JString*>(it->next());
                JString* value=dynamic_cast<JString*>(properties->get(key));
                JSystem::setProperty(key,value);
            }
        }

        if (line->hasOption(new JString("help"))){
            JHelpFormatter* formatter=new JHelpFormatter();
            formatter->printHelp(new JString("jcpp"),options);
            return 0;
        }
```