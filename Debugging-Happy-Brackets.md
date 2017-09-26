It is possible to step through and debug the Happy Brackets Application using the IntelliJ IDE.

From IDE menu, click _Run->Edit Configurations..._

Create a new Application Configuration by clicking the + sign.

Add the following parameters to configuration:
Main Class: net.happybrackets.device.DeviceMain
Program Arguments: buf=1024 sr=44100 bits=16 ins=0 outs=1 start=true access=local
Use Class Path of module: HappyBrackets_main

Additionally, the working directory needs to be set to the absolute path of HappyBrackets folder inside the device folder. If this step is not followed, the Application will crash when trying to load the configuration file.

[[images/debug-configuration.png|Build Plugin]]

You can now debug by clicking Run->Debug from IDE Menu
