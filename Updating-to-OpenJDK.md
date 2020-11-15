First, I must specify two things. Today's Date is 14-Nov-2020, and [our current Java version is specified here.](https://github.com/MegaMek/megamek/wiki/Java-and-MegaMek).

This guide is written to assist one in switching to the recommended version when using OpenJDK.

Steps:
1. Uninstall your current Java install **first**, or you **will** have problems (multiple players have found this out the hard way and reported it to me)
2. Go to https://adoptopenjdk.net/ and choose OpenJDK of the version recommended at the top of this file. For the JVM to install, one must considered the difference between the two (at time of writing) versions. HotSpot is the recommended install in almost all cases, however those requiring minimal RAM usage or to interface with IBM's JDK should instead select this one. 
3. Download and run the installer.