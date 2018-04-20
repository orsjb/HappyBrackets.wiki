Instead of downloading and opening a new version of the HappyBrackets developer kit, a script has been provided to allow you to automatically update your existing HappyBrackets Developer kit with the latest version. 

#Updating from HappyBrackets project
You can update the HappyBrackets SDK by running the update-developer-kit script in the config folder of the IntelliJ HappyBrackets Project.  If you do not have the script in your project, you will need to download and run the script.

#Downloading and running the update-developer-kit script
If your version of the HappyBrackets Project does not have the update script, follow these steps to update your Kit.

##Download the script to your computer
Open a terminal and navigate to the HappyBrackets developer Kit folder.  Executing the `ls` command should display similar to below.

    Angelos-MacBook-Pro:HappyBrackets Developer Kit angelo$ ls
    Device					_README.txt
    HappyBrackets Project			
    HappyBrackets_IntelliJ_Plugin.zip	

You need to download [update-package.sh](http://www.happybrackets.net/downloads/update-package.sh) to the base folder of your HappyBrackets Developer Kit. Your folder should now look like this

    Angelos-MacBook-Pro:HappyBrackets Developer Kit angelo$ ls
    Device					_README.txt
    HappyBrackets Project			clean.sh
    HappyBrackets_IntelliJ_Plugin.zip	update-package.sh

Make the update-package file executable by running the command `chmod a+x update-package.sh` 


