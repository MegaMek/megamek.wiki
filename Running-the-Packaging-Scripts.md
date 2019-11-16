## Release Procedure
The procedure for generating a release is nearly the same for each project.
1. Change the version number to the release version by removing __-SNAPSHOT__ from the end. This is done in the following areas:
### MegaMek: 
* src/megamek/MegaMek.java
* docs/history.txt
* MegaMekRoot/build.gradle
### MegaMekLab: 
* src/megameklab/com/MegaMekLab.java
* docs/history.txt
* build.gradle
### MekHQ: 
* resources/mekhq.resources/MekHQ.properties
* docs/history.txt
* MekHQRoot/build.gradle

2. Commit the changes. If not using the clone-from-local option (see below), push the changes.
3. Run the **publish local** task
4. Run the **release** task. If building releases for all packages at once, you can run the **releaseAll** task in MekHQ to build all of them at once. The packages will be found in build/distributions.
5. Run the **publish** task in each project and upload to the mavenrepo repository on GitHub as above.
6. For each project, go to https://github.com/MegaMek/(projectname)/releases/new, set the tag version to the version number, add the release name, copy the change log for that version from the history.txt file, and drop the release packages in the upload window, and click __Publish Release__.
7. Increment the version numbers and add -SNAPSHOT to the end and change them as in step 1, adding a new section to the docs/history.txt files. Commit and push.