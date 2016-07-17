The Gradle build file in this project has a "bundle" task which will build a zipped project folder and upload it to happybrackets.net/downloads. This resource is available for people who want to use HappyBrackets without having to be exposed to the full developer project, including gradle and all the source code. The structure of the resulting project folder is as follows:

* A Readme.
* A "HappyBrackets Project" folder. The purpose of this IntelliJ project is for users to create their own HB compositions. It contains:
    * IntelliJ project file, all set up and ready to go, including autocompile of all classes to build dir, and ability to bundle your new classes into a jar (so that you can set them to autorun on the device if you want)
    * libs/ containing HB.jar (which includes all dependencies and a docs folder with docs for all libraries and dependencies
    * src/ examples, tutorials and your new compositions (but NOT all of the source code and test code from the main project)
    * data dir containing audio and nylon guitar audio samples
* The file "HappyBrackets_IntelliJ_Plugin.zip", which can be imported as a plugin into IntelliJ.
* A "Device" folder. The purpose of this folder is to maintain one or more 'mirrors' of anything you want to be set up on your devices, including any audio files, additional classes, custom scripts, and also the latest HB.jar, in case this is updated. It contains:
    * A "HappyBrackets" folder, which is a direct mirror of what lives at ~/HappyBrackets on the device. It contains:
        * config dir. Contains config for the device.
        * data dir. Contains all data / resources including audio and also a "myClasses" dir where users can put any classes they want to add to the library.
        * scripts dir. Contains scripts, in particular the run.sh script.
        * setup dir. Contains any files that will be pushed to elsewhere on the device (e.g., /etc/networks/interfaces), as well as a setup script to do this.
    * A script that can be used to manage sending all or some of the above elements to the device. 

A diskimage of Raspbian lite bundled with Java and HappyBrackets is available separately.