## Weird artifacts/Screen Distortions ##

You can try one of these solutions.
Adding the following flags in the Megamek.l4j.ini and Mekhq.l4j.ini file. 

`-Xmx2048m -Dsun.java2d.d3d=false`

-or-

`-Xmx2048m -Dsun.java2d.opengl=true`

**For systems with 16 Gig**

`-Xmx4096m -Dsun.java2d.d3d=false`

-or-

`-Xmx4096m -Dsun.java2d.opengl=true`

**Systems with 32 gig of memory should safely be able to go to**

`-Xmx8192m -Dsun.java2d.d3d=false`

-or-

`-Xmx8192m -Dsun.java2d.opengl=true`

***

For MegaMekLab issues add the following to the MegaMekLab.l4j.ini

`-Xmx1024m -Dsun.java2d.d3d=false`

-or-

`-Xmx1024m -Dsun.java2d.opengl=true`

***

If you still have issues with UI Scaling some players have reported success adding

`-Dsun.java2d.uiScale=1`
