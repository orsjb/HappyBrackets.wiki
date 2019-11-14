## Installing IntelliJ IDEA
After setting up the Java 8 SDK, you need to install IntelliJ IDEA. This is the Java development environment that HappyBrackets integrates with via its plugin.

Download and install IntelliJ V 2018.3 [IntelliJ IDEA](https://www.jetbrains.com/idea/download/other.html).  There is currently an issue with Versions 2019 and later with respect to the version of Java being used.
When you get to the download page, select the Free Community version

[[images/setup/intellij/download-intellij.png|IntelliJ IDEA Download Page]]

For a Linux machine, you will probably have to download the archive and extract to your desktop. You can run from a terminal from the bin directory. 

[[images/setup/intellij/linux-intellij-1.png|Intellij IDEA bin directory]]

Alternatively, you can make desktop file so you can just run from the mouse. Point the target in your desktop file to the `idea.sh` in the IntelliJ bin folder
[[images/setup/intellij/linux-intellij-2.png|Desktop File]]

## Configure IntelliJ IDEA
The IntelliJ package needs to be configured before you can develop on it. This involves two steps. First, you need to configure IntelliJ to work with the Java Development Kit. Second, you need to install the HappyBrackets Plugin.

### Configure JDK 8 on IntelliJ
We need to configure Intellij so it will know where to load the Java 8 SDK.

Start IntelliJ and close any projects if you had opened or created one.

From the _Configure_ dropdown, select _Project Defaults_ and then _Project Structure_.
[[images/setup/intellij/jdk-1.png|Intellij Configure JDK 1]]

See if the JDK has been automatically detected by Intellij. Click _SDK's_ under the _Platform Settings_ section and check that you have _1.8_ installed, as shown in the image below. If it is not, we will need to configure this.

[[images/setup/intellij/mac-java-SDK.png|Intellij Configure JDK 2]]

If _1.8_ was not displayed, click on the _+ (Add New SDK)_ button.

[[images/setup/intellij/jdk-3.png|Intellij Configure JDK 3]]

Select _JDK_ option

[[images/setup/intellij/jdk-4.png|Intellij Configure JDK 4]]

Navigate to the path where the SDK is installed.
[[images/setup/intellij/mac-java-SDK-2.png|Intellij Configure JDK 5]]

on a windows machine, it may look like this.
[[images/setup/intellij/jdk-5.png|Intellij Configure PC JDK 5]]


on a Linux machine, point it to where you downloaded the JDK
[[images/setup/intellij/linux-java-sdk.png|Intellij Configure Linux JDK 5]]

After selecting the folder, click the _Apply_ button, followed by _OK_.
[[images/setup/intellij/mac-java-SDK-3.png|Intellij Configure JDK 6]]

***

[<< Previous](Install-JAVA-8-SDK)  [Next >>](Install-HappyBrackets-Plugin)

See also
[Setting up your computer](Setting-Up-Your-Computer-for-HappyBrackets)