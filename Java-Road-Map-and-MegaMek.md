There have been lots of questions around [Oracle Java SE Support Roadmap.](https://www.oracle.com/technetwork/java/javase/eol-135779.html)

Our response is:

The roadmap is about how long they will provide public support for certain versions. Java 9 and 10 (shown as 18.3 on the table) are both short term, which means that they stop providing support when the next version is released. Java 11 (or 18.9, not shown on the table) is scheduled for release in September, but will be long-term support (LTS), which means that they will provide updates and fixes for at least five years. Support for Java 8 will also end at that time.

None of this has any effect on MegaMek for now. As far as I'm aware it should run fine on 8, 9, or 10, but we'll have to make some packaging changes in the next few months so it will run on 11 when it's released.