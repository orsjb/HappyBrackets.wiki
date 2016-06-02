# Structure

The git repo contains two IntelliJ projects. HappyBrackets is the core project, managed by Gradle. The IntelliJ Plugin project simply adds the functionality of an IntelliJ plugin. HappyBrackets has a number of jar dependencies managed through Gradle, including the Beads project (github.com/orsjb/beads) which is in active development along with this project. The IntelliJ plugin project depends directly on the HappyBrackets project, via an IntelliJ config.

# Dev Notes

* Gradle task "bundle" builds a single jar file called HB.jar which includes ALL Java including dependent libraries. It then compiles together all of the assets needed to put on the pi: HappyBrackets directory containing libs/HB.jar, config/various_config_files, scripts/various_scripts, data. Zips all of this. This zip is stored at happybrackets.net/downloads/HappyBracketsRuntime.zip, where it can be pulled down onto devices.
* TBD, we will also deploy HappyBracketsDevKit.zip which will contain everything you need to set up your IntelliJ coding environment. 
* scripts dir contains shell scripts for pushing elements onto device.
* The IntelliJ Plugin can be built from the contextual menu on the plugin project file from within IntelliJ. The result is a zip file which users can import into their IntelliJ setup.