## Release Procedure
The procedure for generating a release is nearly the same for each project.
1. From Gradle Menu (in IDEA) MekHQ-Tasks-build-CleanAll

2. Change the version number to the release version by removing __-SNAPSHOT__ from the end. This is done in the following areas:
### MegaMek: 
* src/megamek/SuiteConstants.java
* docs/history.txt
* MegaMekRoot/build.gradle
### MegaMekLab: 
* docs/history.txt
* MegaMekLabRoot/build.gradle
### MekHQ:
* docs/history.txt
* MekHQRoot/build.gradle

3. Commit the changes as **Development snapshot <v0.XX.X>** If not using the clone-from-local option (see below), push the changes.
4. Run the **publishToMavenLocal** task for each project.
6. Run the **release** task. If building releases for all packages at once, you can run the **releaseAll** task in MekHQ to build all of them at once. The packages will be found in build/distributions.
6. Run the **publishPublish__LibraryPublicationToMavenRepository** task in each project
7. In the build directory of each project, upload the 'org' folder from inside mavenrepo folder. Use the upload files function on the GitHub webpage interface to drop it into the root directory. Do this for each project.
8. For each project, go to https://github.com/MegaMek/(projectname)/releases/new, set the tag version to the version number, add the release name, copy the change log for that version from the history.txt file, and drop the release packages in the upload window, and click __Publish Release__.

     FOR STABLE ONLY
     On the website delete the old stable branch. Then using website create new stable branches built off current state of master.
     https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-and-deleting-branches-within-your-repository

9. Increment the version numbers and add -SNAPSHOT to the end and change them as in step 1, adding a new section to the docs/history.txt files. Commit and push as **Ready to Develop <v0.XX.X>**
10. Run the **publishPublish__LibraryPublicationToMavenRepository** task again.
11. Use the upload files function on the GitHub webpage interface to drop it into the root directory. Do this for each project.