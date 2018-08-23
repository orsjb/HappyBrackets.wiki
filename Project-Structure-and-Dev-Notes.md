# Structure

The git repo contains two main IntelliJ projects, a Distribution folder (which contains the HappyBrackets Developer Kit - go to [[What's in the Developer Kit Download]] for more info) and a DeviceSetup folder containing some scripts and configuration files for the device setup. HappyBrackets is the core project, and is managed by Gradle. The IntelliJ Plugin project simply adds the functionality of an IntelliJ plugin, and depends on the HappyBrackets project in turn. HappyBrackets has a number of jar dependencies managed through Gradle, including the Beads project (github.com/orsjb/beads) which is in active development along with this project. The IntelliJ plugin project depends directly on the HappyBrackets project, via an IntelliJ config.

NOTE: A source of confusion is that there is a "HappyBrackets" IntelliJ project, and then under Distribution there is also a "HappyBrackets Project" IntelliJ project. The former is the main HappyBrackets source code. The latter is an example / educational project with tutorials and examples that is distributed as part of HappyBrackets.

# Dev Notes

* Follow instructions to install Git on your system https://www.atlassian.com/git/tutorials/install-git

* Follow instructions to install Gradle for your system. https://gradle.org/install/#manually

* Building the Happy Brackets IntelliJ plugin will require that the project SDK for the plugin project be set to "IntelliJ Platform Plugin SDK". To set this, open the project, Select File->Project Structure 

[[images/intelij-plugin-project-settings.png|Project Plugin SDK]]


* Building the Developer Kit involves fours steps, Building the Jars, Packing Runtime, Building Plugin, and packing dev Kit.  They MUST be done in that order for a successful deployment.
 
** Gradle task "deploy" (called from within the HappyBrackets IntelliJ project folder) builds a single jar file called HB.jar which includes ALL Java classes including those from dependencies, runs tests, and generates Javadocs. It then compiles together all of the assets needed for the HappyBrackets Device Runtime, including copying HB.jar and javadocs to the required locations. It also packs the Project Template and embedded resources into the Plugin Project.  Note that you must be connected to the internet to do this, otherwise, some online dependencies will fail.
On your mac, you can do this by simply running the file called "gradle-deploy.command" from the finder. From time to time, the gradle deploy fails some of the tests. In this instance, exit IntelliJ and run the "gradle-deploy.command" from the finder. 

[[images/gradle-deploy.png|Gradle Deploy]]

** Gradle task "packDeviceRuntime" packs the device files into the zip File and names it based on the version number. The resultant zip file will have the major, minor, and build version numbers in it's name. Eg "HappyBracketsDeviceRuntime-X.X.X.zip".  At this point it also automatically modifies the version details for the plugin.

[[images/gradle-pack-device-runtime.png|Gradle packDeviceRuntime]]


** The IntelliJ Plugin must be built from the contextual menu on the plugin project file from within IntelliJ. The result is a zip file which users can import into their IntelliJ setup. 

[[images/build-plugin.png|Build Plugin]]

** Gradle task "packDevKit" will copy the built plugin and zip it with any other folders required in the final zip file. The resultant zip file will have the major, minor, and build version numbers in it's name. Eg "HappyBracketsDeveloperKit-X.X.X.zip"

[[images/gradle-pack-dev-kit.png|Gradle packDevKit]]



* The scripts directory contains shell scripts for pushing elements onto devices.

* The Distribution directory contains a script, upload.sh, to upload to happybrackets.net, but no use without the password ;-)