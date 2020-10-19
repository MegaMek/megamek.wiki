## Running under Java 9+
(Only applies to releases before 0.45.2)

Java 9 includes a new way to split libraries ("JAR" files) into modules. This means that some Java classes, which were until Java 8 part of the normal Java installation, aren't automatically found. Adding the following to the command line or the `*.l4j.ini` files (Windows package) or the value for DEFAULT_JVM_OPTS in the startup scripts (generic package) fixes it for now.

`--add-modules java.se.ee`


## Weird artifacts/Screen Distortions ##

You can try one of these solutions.
Adding the following flags in the Megamek.l4j.ini and Mekhq.l4j.ini file

-Xmx1200m -Dsun.java2d.d3d=false

-or-

-Xmx1200m -Dsun.java2d.opengl=true

If you've edited your ini files previously to increase memory to the programs you can keep the value in the Xmx comment.
i.e it could be 

-Xmx2048m -Dsun.java2d.d3d=false

-or-

-Xmx2048m -Dsun.java2d.opengl=true