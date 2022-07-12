First, I must specify two things. Today's date is 23-Oct-2021, and [our current supported Java version(s) are specified here](https://github.com/MegaMek/megamek/wiki/Java-and-MegaMek).

This guide is written to assist one in switching to the recommended version when using Adoptium.

Steps (need to be followed exactly!):
1. Uninstall your current Java install **first**, or you **will** have problems (multiple players have found this out the hard way and reported it to us)
2. Reboot your machine.
3. Go to https://adoptium.net/temurin/archive and in the dropdown menu (circled in red) make sure the version **11** is selected. 

![Make sure the version is 11.](https://i.imgur.com/PEO5miH.png)
# **WE DO NOT SUPPORT ANY HIGHER VERSIONS OF JAVA!!!**

4. Download the version for your OS
5. Download and run the installer.
6. When you get to the install options (**This is a critical step**):

![](https://i.imgur.com/yZR2GTIl.png)

You need to change the bottom 2 (Set JAVA_HOME variable, and JavaSoft (Oracle) registration keys) to be installed. Click the drop down and set to "Will be installed on local hard drive"

![](https://i.imgur.com/BTA4cpFl.png)

When done it should look like this:

![](https://i.imgur.com/FWXRvx7l.png)

5. Click next to finish the install.
7. Reboot your machine.

You should now have the recommended Java version installed.