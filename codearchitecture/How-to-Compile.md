# Before compiling JCPP for the first time

Some of the JCPP modules depend on artifacts of the [Eclipse CDT](http://www.eclipse.org/cdt/) (C/C++ Development Tooling). Eclipse CDT is used to parse and construct ASTs of the C++ code.
Since Eclipse artifacts are not available as Maven artifacts on a public repository, it is required to convert them into Maven artifacts and install them into your local Maven repository.

Maven Tools 4 Eclipse [<https://wiki.eclipse.org/Maven_Tools_4_Eclipse>] is a public utility that allows us to easily do the conversion. Starting from a zipped eclipse distribution is it able to generate a Maven repository of all its artifacts including the necessary Maven pom files.

JCPP currently depends on the CDT artifacts from the "Luna" distribution of the "Eclipse IDE for C/C++ Developers".

Before compiling JCPP, follow the below steps to install the necessary Eclipse artifacts into your local Maven repository:
- Download 0.13 source snapshot of the m4e utility [<http://git.eclipse.org/c/dash/org.eclipse.dash.m4e.tools.git/snapshot/org.eclipse.dash.m4e.tools-0.13.zip>]
- Compile the m4e utility with the following command line:
	`mvn clean package assembly:single`
- The above command should produce the following jar file:
	`.\target\org.eclipse.dash.mt4e-0.13.0-jar-with-dependencies.jar`
- Create a new empty work folder (e.g. D:\m4e). Copy and rename the m4e jar with dependencies to `mt4e-0.13.0.jar`
- Create a new empty folder "downloads" within the work folder (e.g. D:\m4e\downloads)
- Download the "Luna" distribution of the "Eclipse IDE for C/C++ Developers" available here [<http://www.eclipse.org/downloads/>]
- Move the downloaded eclipse distribution zip file into the created "downloads" folder (D:\m4e\downloads)
- open a new command prompt or shell and change directory to the work folder (D:\m4e)
- launch the following command:
	`java -jar mt4e-0.13.0.jar convert org.eclipse:eclipse-cpp-luna:4.4-R`

	**Note:** the last argument just tells m4e to generate a pom at the specified Maven coordinates with a dependency management section listing all the converted artifacts. You needn't use that pom, because the main pom in the JCPP project already has that dependency management section.

	**Note:** *In case the conversion fails* to convert org.apache.ant:org.apache.ant, please delete it from the extracted eclipse plugins folder `.\tmp\<eclipse distribution name>\eclipse\plugins` and run the m4e tool again. (e.g. delete D:\m4e\tmp\eclipse-cpp-luna-R-win32-x86_64\eclipse\plugins\org.apache.ant_1.9.2.v201404171502)

	The converted Eclipse artifacts should appear in the following folder within the work directory .\tmp\m2repo (e.g. D:\m4e\tmp\m2repo)

- Copy the artifacts from the m2repo folder into you local Maven repository folder to install them.

You should now be ready to build JCPP normally by invoking Maven: `mvn clean install`

TODO:
- Show command line and run sample
- Show how to run the existing tests
