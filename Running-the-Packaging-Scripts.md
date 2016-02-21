#MegaMek
1. Edit history.txt and MegaMek.java version numbers
2. Export new Official Unit List with java -jar MegaMek.jar -oul
3. Commit & push with development snapshot &gt;version&lt;
4. Run ant -f packaging.xml
5. Close all tickets for the release
6. Go to https://sourceforge.net/projects/megamek/files/development/
7. Click add folder, create one named "snapshot yyyy-mm-dd" with the current date
8. Upload the release zips to that folder, and add a readme.txt with just the changes from that version (pull history.txt section for that version)

#MegaMekLab
1. Add the new MegaMek.jar that was built above
2. Edit history.txt and MegaMekLab.java version numbers
3. Commit & push with development snapshot >version<
4. Run ant -f packaging.xml
5. Close all tickets for the release
6. Go to https://sourceforge.net/projects/megameklab/files/megameklab/
7. Click add folder, create one named "MegaMekLab >version<"
8. Upload the release zips to that folder, and add a readme.txt with just the changes from that version (pull history.txt section for that version)

#MekHQ
1. Add the new MegaMek.jar and MegaMekLab.jar files created by the 2 previous builds above
2. Edit history.txt, packaging.xml, packaging_local.xml, and MekHQ.properties version numbers
3. Commit & push with development snapshot >version<
4. Run ant -f packaging.xml
5. Close all tickets for the release
6. Go to https://sourceforge.net/projects/mekhq/files/development/
7. Click add folder, create one named "MekHQ->version<" with the current date
8. Upload the release zips to that folder, and add a readme.txt with just the changes from that version (pull history.txt section for that version)

#Post Packaging
1. Update the dowload links on megamek.info/downloads
2. Create a new release thread on the bt forums, and a new blog post on the main page
3. Set up MegaMek.java and history.txt with next dev version number
4. Set up MegaMekLab.java and history.txt with next dev version number
5. Set up MekHQ.properties, packaging.xml, packaging_local.xml, and history.txt with next dev version number
6. Commit each project as ready to develop <version>