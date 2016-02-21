#MegaMek
1. Edit history.txt and MegaMek.java version numbers
2. Export new Official Unit List with java -jar MegaMek.jar -oul
3. Commit & push with development snapshot &lt;version&gt;
4. Run ant -f packaging.xml
5. Close all tickets for the release
6. Go to https://github.com/MegaMek/megamek/releases/new
7. Upload the release zips and copy the changelog for that version (pull history.txt section for that version)
8. Set tag version to the release version, and from the dropdown next to it choose the git commit for that version
9. Set release title to the release version as well, then click Publish Release

#MegaMekLab
1. Add the new MegaMek.jar that was built above
2. Edit history.txt and MegaMekLab.java version numbers
3. Commit & push with development snapshot &lt;version&gt;
4. Run ant -f packaging.xml
5. Close all tickets for the release
6. Go to https://github.com/MegaMek/megameklab/releases/new
7. Upload the release zips and copy the changelog for that version (pull history.txt section for that version)
8. Set tag version to the release version, and from the dropdown next to it choose the git commit for that version
9. Set release title to the release version as well, then click Publish Release

#MekHQ
1. Add the new MegaMek.jar and MegaMekLab.jar files created by the 2 previous builds above
2. Edit history.txt, packaging.xml, packaging_local.xml, and MekHQ.properties version numbers
3. Commit & push with development snapshot &lt;version&gt;
4. Run ant -f packaging.xml
5. Close all tickets for the release
6. Go to https://github.com/MegaMek/mekhq/releases/new
7. Upload the release zips and copy the changelog for that version (pull history.txt section for that version)
8. Set tag version to the release version, and from the dropdown next to it choose the git commit for that version
9. Set release title to the release version as well, then click Publish Release

#Post Packaging
1. Update the dowload links on megamek.info/downloads
2. Create a new release thread on the bt forums, and a new blog post on the main page
3. Set up MegaMek.java and history.txt with next dev version number
4. Set up MegaMekLab.java and history.txt with next dev version number
5. Set up MekHQ.properties, packaging.xml, packaging_local.xml, and history.txt with next dev version number
6. Commit each project as ready to develop &lt;version&gt;