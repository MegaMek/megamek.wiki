First, I must specify two things. Today's date is 21-January-2024, and [our current supported Java version(s) are specified here](https://github.com/MegaMek/megamek/wiki/Java-and-MegaMek).

This guide is written to assist one in switching to the recommended version when using Adoptium.


***

### The Steps below (need to be followed **EXACTLY!**):

***

1. **Uninstall Your Current Java Install**: Uninstall your current Java installation **first**, or you **will** have problems (multiple players have found this out the hard way and reported it to us).

***

2. **Reboot Your Machine**: This ensures that all changes take effect properly.

***

3. **Go to Adoptium Archive: [Adoptium Archive](https://adoptium.net/temurin/archive/?version=11)**

Go to and make sure the dropdown menu (highlighted yellow and underlined in red) says version **11 - LTS** is selected.

Find your OS and _unless_ you are planning to code for the projects you only need the JRE version. The JDK (Java Development Kit) isn't required and just has extra files.

Make sure to download the **64-bit version** (underlined in Red for Windows) for your OS. If you are on an old version of Windows (XP and before) you'll need to 32 bit Java and its likely the MILESTONE won't run. You'll need to stay with the old 0.48.0 Stable. 

![image](https://github.com/MegaMek/megamek/assets/13752452/01819108-d91c-449c-905c-2c9be6e6094c)


***

   Note:

     If using the 0.49.7-MILESTONE you **MUST** use **Java 11**.

   If using 0.49.11-Development releases or later.

     Support has been added for Java 17, which is **ONLY** available for 0.49.11 or higher versions.

***

## However, the recommended version of Java is still **Java 11 - LTS**.

***

4. **Download for Your OS**: Select and download the version appropriate for your operating system.

***

5. **Run the Installer**: Download and execute the installer file.

***

6. **Install Options (Critical Step)**:
   
   When you get to the install options, you need to change the bottom 2 (Set JAVA_HOME variable, and JavaSoft (Oracle) registration keys) to be installed. Click the drop-down and set to "**Will be installed on local hard drive**".

![image](https://github.com/MegaMek/megamek/assets/13752452/d6868387-0956-4a0f-89f9-8230873b6b48m)

   When done, it should look like this:

![image](https://github.com/MegaMek/megamek/assets/13752452/3e2d1a93-267f-45d4-8b75-49bd082c1b78)

***


7. **Complete Installation**: Click next to finish the install.

***

8. **Reboot Again**: Reboot your machine to finalize the installation.

***

If this doesn't work, return to step 1, and redo all steps and double check STEP 6! 

You should now have the recommended Java version installed.
