## Introduction and Pre-Amble

### Release Highlights for MegaMek

#### New Features
- [List of new features specific to MegaMek]

#### Improvements
- [List of improvements specific to MegaMek]

### Release Highlights for MegaMekLab

#### New Features
- [List of new features specific to MegaMekLab]

#### Improvements
- [List of improvements specific to MegaMekLab]

### Release Highlights for MekHQ

#### New Features
- [List of new features specific to MekHQ]

#### Improvements
- [List of improvements specific to MekHQ]

## Java 21 is _Required_

The MegaMek Launcher installers come with Java 21 built in, so launcher users don't need to install Java.

If you download the archive yourself, you need **Java 21 LTS**. See [Java and MegaMek](https://github.com/MegaMek/megamek/wiki/Java-and-MegaMek) and our guide to [Updating to Adoptium (Eclipse Temurin Open Source Java)](https://github.com/MegaMek/megamek/wiki/Updating-to-Adoptium-(Eclipse-Temurin-Open-Source-Java)).

## A Few Reminders
### Release Types: Core and Experimental
Starting with 51.01, Core and Experimental releases replace the Milestone system. Please see [this link](https://github.com/MegaMek/megamek/wiki/Milestone-Releases) for details.

### The MegaMek Launcher
The launcher installs, updates and removes MegaMek, MegaMekLab and MekHQ for you. Read more in [Feature Highlight: The MegaMek Launcher](https://megamek.org/2026/11/02/Feature-Highlight-The-MegaMek-Launcher.html).

### State of the Universe (January 19, 2024)
If you haven't given the [State of the Universe (read here if you missed it)](https://bg.battletech.com/forums/index.php?topic=83774.0) a read, please do. There's lots of information in there that is still recent and relevant.

## User Data Directory for MegaMek, MegaMekLab, and MekHQ

We've added a customizable **User Data Directory** feature. This allows you to set a single external directory for storing game resources like units, camos, and fonts, which is accessible across different installations and versions of MegaMek, MegaMekLab, and MekHQ.

#### Key Points:
- **Set a Custom Directory:** Choose any location on your computer (e.g., `D:/myMMStuff`) to keep your game resources.
- **File Placement:**
    - Fonts and units (.mtf, .blk) can be placed anywhere within this directory.
    - Camo images in `/data/images/camo/`
    - Portrait images in `/data/images/portraits/`
    - Unit fluff images in `/data/images/fluff/<unit type>/`
    - Rank and award definition files (.xml) in `/data/universe/`
- **Consistent Access:** Resources in this directory are usable across different game versions and modules without needing to relocate them for each new install.
- **Implementation:** Set up this directory via the client settings. A game restart is required for changes to take effect.

## Important: MekHQ Campaign Update Instructions

It is critical to follow the update steps to ensure the integrity of your MekHQ campaign when updating between versions. Failure to follow them can result in the corruption of your campaign file.

**Always back up your campaign and custom files before updating.** MekHQ is **NOT** backward compatible, and the launcher can't roll back to an older version.

The steps differ for launcher and manual installs. Follow them here: [Moving MekHQ Campaign Files between versions](https://github.com/MegaMek/megamek/wiki/Moving-MekHQ-Campaign-Files-between-versions).

## Social Media

Join our [official MegaMek Discord](https://discord.gg/megamek), our primary community hub for the suite. We offer superior voice support, individual channels, and assistance for the [official public servers](https://megamek.games). We're also part of community Discords [Everything BattleTech](https://discord.gg/gyXMWjT) and [Classic BattleTech](https://discord.gg/D9jFn52). Find us on Facebook at [MegaMek BattleTech](https://www.facebook.com/groups/5124394675) and [MegaMek](https://www.facebook.com/MegaMek).

### Contributing

Interested in contributing? [Find out how here](https://megamek.org/wiki/I-want-to-help).

## Change Logs (Release Specific) and Download Links

**Using the MegaMek Launcher?** Press **Update** on your installation to get this release. The links below are for manual downloads.

### MegaMek Change Log
[Download](LINK TO RELEASE)

### MegaMekLab Change Log
[Download](LINK TO RELEASE)

### MekHQ Change Log
[Download](LINK TO RELEASE)
