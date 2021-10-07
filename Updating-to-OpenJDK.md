First, I must specify two things. Today's date is 31-Dec-2020, and [our current Java version is specified here](https://github.com/MegaMek/megamek/wiki/Java-and-MegaMek).

This guide is written to assist one in switching to the recommended version when using OpenJDK.

Steps:
1. Uninstall your current Java install **first**, or you **will** have problems (multiple players have found this out the hard way and reported it to me)
2. Reboot your machine.
2. Go to https://adoptopenjdk.net/ and choose OpenJDK of the version recommended at the top of this file. For the JVM to install, one must considered the difference between the two (at time of writing) versions. HotSpot is the recommended install in almost all cases, however those requiring minimal RAM usage or to interface with IBM's JDK should instead select OpenJ9. 

![](https://i.imgur.com/qvGM33el.png)

3. Download and run the installer.
4. When you get to the install options:

![](https://i.imgur.com/yZR2GTIl.png)

You need to change the bottom 2 (Set JAVA_HOME variable, and JavaSoft (Oracle) registration keys) to be installed. Click the drop down and set to "Will be installed on local hard drive"

![](https://i.imgur.com/BTA4cpFl.png)

When done it should look like this:

![](https://i.imgur.com/FWXRvx7l.png)

5. Click next to finish the install.
6. Reboot your machine.

You should now have the recommended Java installed.