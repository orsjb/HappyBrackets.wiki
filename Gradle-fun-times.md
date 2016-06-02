# Building with Gradle #

HappyBrackets uses the Gradle build system.

## Gradle and HappyBrackets ##
Gradle defines specific actions as tasks. The tasks we are interested in for HappyBrackets are:
* build
* bundle

### build task ###
This task builds the java source and runs the test suite. It will also resolve any dependencies declared in your ```build.gradle```.

### bundle task ###
This task calls the build task, the javadoc task and bundles all our dependencies and classes into the HB.jar

## Gradle and Idea ##
Idea comes with support for Gradle. When you open the project you should be prompted to import the Gradle project, accept this import. now you will be able to create build profiles for your idea session.

##Gradle from the command line ##
If you want to compile the HappyBrackets project call ```./gradlew build``` in the project directory (windows: ```gradlew build```)

To create a complete HB.jar file for your PI run:
```./gradle bundle```  (windows: ```gradlew bundle```)
This will also build a javadoc from the project.