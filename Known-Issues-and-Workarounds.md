## Running under Java 9+

Java 9 includes a new way to split libraries ("JAR" files) into modules. This means that some Java classes, which were until Java 8 part of the normal Java installation, aren't automatically found. Adding the following to the command line or the `megamek.l4j.ini` file fixes it for now. A more comprehensive solution is very close.

`--add-modules java.se.ee`
