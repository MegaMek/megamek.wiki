# MegaMek

* Edit history.txt and MegaMek.java version numbers
    * megamek/src/megamek/MegaMek.java
    * megamek/docs/history.txt
* Run ant -f build.xml to create a new MegaMek.jar
* Export a new Official Unit List with java -jar MegaMek.jar -oul (creates docs/OfficalUnitList.txt)
    * Right-click the new Megamek.jar > Run As > Run Configurations...
    * Project: megamek
    * Main Class: megamek.MegaMek
    * Program Arguments: -oul
    * Working Directory: [Other:] ${workspace_loc:megamek/megamek}
* Export new docs/equipment with java -jar MegaMek.jar -eqdb
* Commit & push with development snapshot \<version\>
* Run ant -f packaging.xml (packaging_local.xml for an unofficial release)
* Close all tickets for the release
* Go to https://github.com/MegaMek/megamek/releases/new
* Upload the release zips and copy the changelog for that version (pull history.txt section for that version)
* Set tag version to the release version, and from the dropdown next to it choose the git commit for that version
* Set release title to the release version as well, then click Publish Release

# MegaMekLab

* Add the new MegaMek.jar that was built above
* Edit history.txt and MegaMekLab.java version numbers
     * src/megameklab.com/MegaMekLab.java
     * docs/history.txt
* Run ant -f build.xml to create a new MegaMekLab.jar
* Commit & push with development snapshot \<version\>
* Run ant -f packaging.xml (packaging_local.xml for an unofficial release)
* Close all tickets for the release
* Go to https://github.com/MegaMek/megameklab/releases/new
* Upload the release zips and copy the changelog for that version (pull history.txt section for that version)
* Set tag version to the release version, and from the dropdown next to it choose the git commit for that version
* Set release title to the release version as well, then click Publish Release

# MekHQ

* Add the new MegaMek.jar and MegaMekLab.jar files created by the 2 previous builds above
* Edit history.txt, packaging.xml, packaging_local.xml, and MekHQ.properties version numbers
     * Referenced Libraries/MekHQ/docs/history.txt
     * src/mekhq.resources/MekHQ.properties
* Run ant -f build.xml to create a new MekHQ.jar
* Commit & push with development snapshot \<version\>
* Run ant -f packaging.xml (packaging_local.xml for an unofficial release)
* Will ask for the root folder of MegaMek and MegaMekLab
     * Unzip/extract a release of MegaMek (OS doesnt matter) and use that root folder's filepath (for zipped up unit files and image atlases for HQ)
     * Use an unzipped MegaMekLab release folder for the MegaMekLab filepath.
* Close all tickets for the release
* Go to https://github.com/MegaMek/mekhq/releases/new
* Upload the release zips and copy the changelog for that version (pull history.txt section for that version)
* Set tag version to the release version, and from the dropdown next to it choose the git commit for that version
* Set release title to the release version as well, then click Publish Release
	
# Post Packaging

* Update the dowload links on megamek.info/downloads
* Create a new release thread on the bt forums, and a new blog post on the main page
* Set up MegaMek.java and history.txt with next dev version number
* Set up MegaMekLab.java and history.txt with next dev version number
* Set up MekHQ.properties, packaging.xml, packaging_local.xml, and history.txt with next dev version number
* Commit each project as ready to develop \<version\>