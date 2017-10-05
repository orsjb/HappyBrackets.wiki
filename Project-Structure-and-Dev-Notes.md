# Structure

The git repo contains two main IntelliJ projects, a Distribution folder (which contains the HappyBrackets Developer Kit - go to [[What's in the Developer Kit Download]] for more info) and a DeviceSetup folder containing some scripts and configuration files for the device setup. HappyBrackets is the core project, and is managed by Gradle. The IntelliJ Plugin project simply adds the functionality of an IntelliJ plugin, and depends on the HappyBrackets project in turn. HappyBrackets has a number of jar dependencies managed through Gradle, including the Beads project (github.com/orsjb/beads) which is in active development along with this project. The IntelliJ plugin project depends directly on the HappyBrackets project, via an IntelliJ config.

NOTE: A source of confusion is that there is a "HappyBrackets" IntelliJ project, and then under Distribution there is also a "HappyBrackets Project" IntelliJ project. The former is the main HappyBrackets source code. The latter is an example / educational project with tutorials and examples that is distributed as part of HappyBrackets.

# Dev Notes

* Follow instructions to install Git on your system https://www.atlassian.com/git/tutorials/install-git

* Follow instructions to install Gradle for your system. https://gradle.org/install/#manually

* Building the Happy Brackets IntelliJ plugin will require that the project SDK for the plugin project be set to "IntelliJ Platform Plugin SDK". To set this, open the project, Select File->Project Structure 

[[images/intelij-plugin-project-settings.png|Project Plugin SDK]]



* Gradle task "deploy" (called from within the HappyBrackets IntelliJ project folder) builds a single jar file called HB.jar which includes ALL Java classes including those from dependencies, runs tests, and generates Javadocs. It then compiles together all of the assets needed for the HappyBrackets Developer Kit, including copying HB.jar, javadocs, and the IntelliJ plugin to the required locations.
[[images/gradle-deploy.png|Gradle Deploy]]

On your mac, you can do this by simply running the file called "gradle-deploy.command" from the finder. From time to time, the gradle deploy fails some of the tests. In this instance, exit IntelliJ and run the "gradle-deploy.command" from the finder.

* The IntelliJ Plugin can be built from the contextual menu on the plugin project file from within IntelliJ. The result is a zip file which users can import into their IntelliJ setup. Note that you must be connected to the internet to do this, otherwise, some online dependencies will fail.

[[images/build-plugin.png|Build Plugin]]

 (you may need to call gradle deploy again once you've done this, to copy the plugin zip file over to the developer kit folder).



* The scripts directory contains shell scripts for pushing elements onto devices.

* The Distribution directory contains a script, upload.sh, to upload to happybrackets.net, but no use without the password ;-)