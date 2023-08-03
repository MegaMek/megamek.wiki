First, I must specify two things. Today's date is 22-Dec-2022, and [our current supported Java version(s) are specified here](https://github.com/MegaMek/megamek/wiki/Java-and-MegaMek).

This guide is written to assist one in switching to the recommended version when using Adoptium.

Steps (need to be followed exactly!):
1. Uninstall your current Java install **first**, or you **will** have problems (multiple players have found this out the hard way and reported it to us)
2. Reboot your machine.
3. Go to https://adoptium.net/temurin/archive and in the dropdown menu (circled in red) make sure the version **11 - LTS** is selected. 

![image](https://github.com/MegaMek/megamek/assets/13752452/5bf19515-2e46-45dc-a718-0cc0783ac61a)

### We have recently added support for Java 17 and is ONLY available for 0.49.11 or higher versions. 
### The recommend version of Java is still **Java 11 - LTS**. 

4. Download the version for your OS
5. Download and run the installer.
6. When you get to the install options (**This is a critical step**):

![](https://i.imgur.com/yZR2GTIl.png)

You need to change the bottom 2 (Set JAVA_HOME variable, and JavaSoft (Oracle) registration keys) to be installed. Click the drop down and set to "Will be installed on local hard drive"

![](https://i.imgur.com/BTA4cpFl.png)

When done it should look like this:

![](https://i.imgur.com/FWXRvx7l.png)

7. Click next to finish the install.
8. Reboot your machine.

You should now have the recommended Java version installed.