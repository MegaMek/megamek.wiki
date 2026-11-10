# Release Types: Core and Experimental

Starting with **51.01**, the Nightly, Development and Milestone releases are retired. They're replaced by two release types, both delivered through the new MegaMek Launcher.

Before getting into it, a reminder: all three programs are still in active development. Think of them like Early Access on Steam, and always keep backups of your campaign (CPNX) files.

## The Two Release Types

### Core
* The standard release for most players. If you're not sure which one to use, use Core.
* Replaces the old Development and Milestone releases.
* Released about every **four months**.
* Patches can be released between Core versions through the launcher, so a single bad bug doesn't mean waiting months for the next release.
* Not every fix will be backported to the current Core release. That's decided case by case.

### Experimental
* Weekly builds, outside of any unexpected emergency patches.
* Aimed at the QA team and players who want to help test.
* **Not intended for normal play.** These builds include new, untested features and bugs.
* If you run Experimental, get very familiar with the **Report Bug** button.

## The MegaMek Launcher

The launcher replaces downloading the full suite from the website or GitHub.

![The MegaMek Launcher showing MegaMek, MegaMekLab and MekHQ in one window](https://megamek.org/assets/images/posts/2026/2026-11-02-the-megamek-launcher/launcher.png)

It handles:

* **Everything in one place:** MegaMek, MegaMekLab, MekHQ and MekBay.
* **Multiple installations:** keep more than one copy of the suite side by side.
* **Java:** the launcher installers come with Java built in, so no more manual Java setup.
* **One-click upgrades:** move to a new release with a single button press.
* **Uninstalling old versions:** remove old installations with a click.
* **Advanced settings:** available from the settings menu.

### Multiple installations

![The launcher managing several installations side by side](https://megamek.org/assets/images/posts/2026/2026-11-02-the-megamek-launcher/other_installations.png)

### Uninstalling old versions

![Uninstalling an old version from the launcher](https://megamek.org/assets/images/posts/2026/2026-11-02-the-megamek-launcher/uninstall.png)

### Advanced settings

![The launcher's settings menu](https://megamek.org/assets/images/posts/2026/2026-11-02-the-megamek-launcher/settings_menu.png)

For more detail, see [Feature Highlight: The MegaMek Launcher](https://megamek.org/2026/11/02/Feature-Highlight-The-MegaMek-Launcher.html). Installation info is on the [Installation page](https://megamek.org/installation.html).

## Why We Changed

* **Upgrading was frustrating.** Moving to a new version meant a manual download and setup every time.
* **Java installs were error-prone.** Getting the right Java version set up cost players and the team a lot of troubleshooting time.
* **Fixes took too long to reach players.** With quarterly releases, one bad bug (like the one in 50.11) could mean waiting three to four months for a fix.

## History

* **Stable / Development:** even-numbered Stable releases and odd-numbered Development releases. Retired because Stable versions fell too far behind Development and release freezes stalled development.
* **Milestone:** every release was tagged Development, and releases that proved stable over a few weeks were retroactively tagged as Milestones. Retired in 51.01 and replaced by Core.
