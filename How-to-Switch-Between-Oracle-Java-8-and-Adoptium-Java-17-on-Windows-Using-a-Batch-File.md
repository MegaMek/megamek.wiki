# How to Switch Between Oracle Java 8 and Adoptium Java 11 on Windows Using a Batch File

Before beginning, please note that these directions require a comfort level with creating batch files and installing different versions of Java. While we have tried to provide detailed instructions, we cannot offer support for every possible combination of setups. Java 17 should be backwards compatible with Java 8, but specific applications may still require Java 8.

### MegaMek Java Requirements
- **0.48.0 Stable**: Requires Java 8; will run on Java 11 and 17.
- **0.49.x Development or Milestone**: Requires Java 11 or Java 17. No other Java versions are officially supported.
- **0.50.x Development or Milestone**: Requires Java 17. No other Java versions are officially supported. (As of May 31st, 2024 this cycle hasn't started)

Managing multiple Java versions on a single machine can be a challenge, especially when different applications require different versions. Here’s a step-by-step guide to help you set up a batch file that lets you switch between Oracle Java 8 and Adoptium Java 17 effortlessly.

We recommend using [Notepad++](https://notepad-plus-plus.org/downloads/) for this. 

## Step 1: Install Java Versions

### 1. Download and Install Oracle Java 8
- Download Oracle Java 8 JDK from the [Oracle website](https://www.oracle.com/java/technologies/javase/javase-jdk8-downloads.html).
- Follow the installation instructions and note the installation path (e.g., `C:\Program Files\Java\jdk-1.8\`).

### 2. Download and Install Adoptium Java 17
- Download Adoptium Java 17 from the [Adoptium website](https://adoptium.net/temurin/releases/?version=17&os=windows&arch=x64&package=jre).
- Follow the installation instructions and note the installation path (e.g., `C:\Program Files\Eclipse Adoptium\jre-17.0.11.9-hotspot\`).

## Step 2: Create the Batch File

1. **Open Notepad++:**
   - Launch Notepad++ from your start menu or desktop shortcut.

2. **Start a New File:**
   - Click on `File` in the top menu bar.
   - Select `New` or press `Ctrl + N` to open a new document.

3. **Copy and Paste the Script:**
   - Copy the following script:

     ```batch
     @echo off
     setlocal

     :menu
     echo =====================================
     echo Choose the Java version to switch to:
     echo =====================================
     echo 1. Oracle Java 8
     echo 2. Adoptium Java 17
     echo 3. Exit
     echo =====================================
     set /p choice=Enter your choice (1, 2, or 3): 

     if "%choice%"=="1" goto set_java8
     if "%choice%"=="2" goto set_java17
     if "%choice%"=="3" goto end
     echo Invalid choice, please try again.
     goto menu

     :set_java8
     set JAVA_HOME=C:\Program Files\Java\jdk-1.8\
     set PATH=%JAVA_HOME%\bin;%PATH%
     echo Switched to Oracle Java 8
     goto end

     :set_java17
     set JAVA_HOME=C:\Program Files\Eclipse Adoptium\jre-17.0.11.9-hotspot\
     set PATH=%JAVA_HOME%\bin;%PATH%
     echo Switched to Adoptium Java 17
     goto end

     :end
     pause
     endlocal
     ```

   - Paste the script into the new document in Notepad++ by right-clicking and selecting `Paste` or pressing `Ctrl + V`.

4. **Modify the Paths:**
   - Replace the paths `C:\Program Files\Java\jdk-1.8\` and `C:\Program Files\Eclipse Adoptium\jre-17.0.11.9-hotspot\` with the actual installation paths for your Java versions.
   - To find these paths:
     - Open `File Explorer`.
     - Navigate to `C:\Program Files\Java` or `C:\Program Files\Eclipse Adoptium`.
     - Note the exact folder names for your installed Java versions.
   - For example:
     ```batch
     set JAVA_HOME=C:\Program Files\Java\jdk-1.8\
     set JAVA_HOME=C:\Program Files\Eclipse Adoptium\jre-17.0.11.9-hotspot\
     ```

5. **Save the File with a .bat Extension:**
   - Click on `File` in the top menu bar.
   - Select `Save As...`.
   - In the `Save as type` dropdown, select `All Types`.
   - In the `File name` field, type `switch-java.bat`.
   - Choose a location where you want to save the batch file (e.g., Desktop or Documents).
   - Click `Save`.

6. **Verify the Saved File:**
   - Navigate to the location where you saved `switch-java.bat`.
   - Ensure the file has a `.bat` extension and is not saved as a `.txt` file.

## Step 3: Use the Batch File

1. **Run the Batch File:**
   - Double-click on the `switch-java.bat` file to run it.
   - If prompted by Windows User Account Control, click `Yes` to allow the program to run.

2. **Interact with the Menu:**
   - A command prompt window will open with a menu similar to the following:

     ```plaintext
     =====================================
     Choose the Java version to switch to:
     =====================================
     1. Oracle Java 8
     2. Adoptium Java 17
     3. Exit
     =====================================
     Enter your choice (1, 2, or 3):
     ```

3. **Make a Selection:**
   - Enter `1` to switch to Oracle Java 8, `2` to switch to Adoptium Java 17, or `3` to exit.
   - Press `Enter` after making your choice.

4. **Verify the Switch:**
   - The script will update your `JAVA_HOME` and `PATH` environment variables to point to the selected Java version.
   - You will see a confirmation message indicating which Java version has been activated.

By following these detailed instructions, even someone who has never created a batch file before can successfully create and use one to switch between Oracle Java 8 and Adoptium Java 17.
