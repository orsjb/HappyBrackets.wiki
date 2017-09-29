After building the new jar with gradle-deploy, the jar file needs to be sent to the Pi. This is done via the scp command.

Navigate to the folder where HB.jar is residing (normally under HappyBackets Devleoper Kit/Device/HappyBrackets)

run the scp command using the name of the device.
scp HB.jar <DEVICENAME>:~/HappyBrackets

For example, for my Pi, I enter the following
scp HB.jar pi@hb-001d43801b7a.local:~/HappyBrackets

When prompted, enter the password