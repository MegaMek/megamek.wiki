# Overview

This goes over a complete development environment setup for MegaMek, MegaMekLab, and MekHQ. It assumes you have some familiarity with your operating system of choice. For all three major platforms, you'll need to make sure you have [Git](https://git-scm.com) and a [Java Development Kit](https://adoptium.net/temurin/releases/?version=17) already installed. We are currently using Java 17 for development.

## Table of Contents

1. [Download and Install IntelliJ IDEA](#step-1-download-and-install-intellij-idea)
2. [Create Accounts and Account Setup](#step-2-create-accounts-and-account-setup)
3. [Git Configuration](#step-3-git-configuration)
4. [Initialize Git Repositories](#step-4-clone-and-setup-local-copies)
5. [Download Reference Copies (Recommended)](#step-5-download-reference-copies-recommended)
6. [Setup IDEA](#step-6-setup-idea)
7. [MekHQ Inspection](#step-7-mekhq-inspection)

## Step 1: Download and Install IntelliJ IDEA

This is currently the preferred IDE for development and the one we'll be going over. We are looking at getting instructions for Eclipse and VS Code as well but will take time. There are certain features of IDEA that make it ideal to ensure compliance with our Coding Style configuration.

Download the [installer](https://www.jetbrains.com/idea/download) for your platform and run through the initial setup. Unless you have a paid account, or access to the GitHub Education, use the Community Edition.

On Windows, there are a few changes that we recommend during installation that you make as indicated below in the image.

![Recommended IDEA Settings](https://i.imgur.com/g7waW02.png)

For Windows users, go ahead and restart. It'll help prevent potential problems later. For all other platforms, carry on.

## Step 2: Create Accounts and Account Setup

You're here on GitHub so, if you haven't already, make a GitHub account and create a fork of the four repositories into your account. This can be done by navigating to each one and clicking the `Fork` button in the top right of the page. Process should be near instant.

The four repositories are at [MegaMek](https://github.com/MegaMek/megamek), [MegaMekLab](https://github.com/MegaMek/megameklab), [MekHQ](https://github.com/MegaMek/mekhq), and [MM Data](https://github.com/MegaMek/mm-data) respectfully.

Be sure to also join our [Discord](https://discord.gg/XM54YH9396) so you can converse with the rest of the development team and get any additional help along the way as well as get early insights into what is being worked on.

## Step 3: Git Configuration

The follow steps are recommended and may later be enforced. Need to configure Git with your name (can be your user name or actual name, something we can use to identify you in essence) and an email address that is verified by GitHub. These two things allows Git to show that they are verified commits by you.

```bash
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```

As an added step, we encourage you to also Sign your commits. This is an extra step that ensures the commits you make really are coming from you as only you'll have the key for it. The instructions for that can be [found here](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits)

## Step 4: Clone and setup local copies

Setup a folder somewhere on your computer to hold your development work. On macOS, if you create a `~/Developer` account you'll get a special icon for it. We suggest a similar path for Linux users as well to keep it in your home folder.

For Windows users, make sure that where you put the folder is NOT managed by OneDrive as it WILL mess things up. We'd suggest at `C:\Developer`.

Inside of this `Developer` folder, create a folder called `MegaMek` to store the four repositories. Whether you wish to contribute to all four or not, we strongly urge you to clone all four as changes in MegaMek or MegaMekLab CAN impact MekHQ and MegaMekLab, changes in MM-Data will impact the other three, and to compile MekHQ you also need MegaMek, MegaMekLab, and MM-Data.

Inside this `MegaMek` folder, clone the four repositories. If you're using a Git GUI, follow their instructions on how to do that. From a terminal window however, enter the following commands:

```bash
git clone https://github.com/JohnDoe/megamek
git clone https://github.com/JohnDoe/megameklab
git clone https://github.com/JohnDoe/mekhq
git clone https://github.com/JohnDoe/mm-data
```

An optional step that will make updating the repositories easier is to run the following commands which configures the main repositories as upstreams to yours.

```bash
cd megamek
git remote add upstream https://github.com/MegaMek/megamek
git fetch --all
git pull upstream main
git push
cd ../megameklab
git remote add upstream https://github.com/MegaMek/megameklab
git fetch --all
git pull upstream main
git push
cd ../mekhq
git remote add upstream https://github.com/MegaMek/mekhq
git fetch --all
git pull upstream main
git push
cd ../mm-data
git remote add upstream https://github.com/MegaMek/mm-data
git fetch --all
git pull upstream main
git push
```

These commands change into each folder, adds the main repositories as upstream remotes, fetches the latest changes into the current branch, and then pushes then to your fork. If all things go well, there will be no errors.

### Updating forks with latest changes

Before starting work on a new branch, it is advised you update all to the latest revisions which can be done as follows from the parent `MegaMek` (not repository) folder:

```bash
cd megamek
git switch main
git pull upstream main
git push

cd ../megameklab
git switch main
git pull upstream main
git push

cd ../mekhq
git switch main
git pull upstream main
git push

cd ../mm-data
git switch main
git pull upstream main
git push
```

## Step 5: Download Reference Copies (Recommended)

Go to [here](https://megamek.org/downloads.html) and download the latest released version of the MekHQ bundle. These allow one to refer to the previous behavior while coding, and are great for keeping ones test campaign files in. For easier references, it is advisable to store them within the same parent `MegaMek` folder.

## Step 6: Setup IDEA

Load up IDEA and go through the initial Welcome screens. You'll eventually get to a screen similar to this: 

<img width="1000" title="IDEA Open Dialog" src="https://github.com/user-attachments/assets/b321fe36-fdef-4c14-a168-7d0d4d22e703" />

In IntelliJ IDEA 2026.1 and later, you may see the following dialog. It is your choice for whether you trust all of the MM core projects or not, but be warned that you may not be able to run the various Gradle commands if you don't.

<img width="653" height="212" alt="IntelliJ Trust Code Dialog" src="https://github.com/user-attachments/assets/82a99a18-687a-47ef-99ab-92ed1c96f554" />

Click on `Open` and navigate to where you cloned the repositories and open up `MekHQ`. You'll might a popup talking about project configurations, select `Gradle Project`.

<img width="302" title="Maven or Gradle" src="https://github.com/user-attachments/assets/7250ad40-5494-4338-84c6-8d09d3333949" />

Give it a few minutes to do what it needs to do. You'll see the progress reported in the bottom right of the window. It'll import MekHQ, MegaMekLab, MegaMek, and MM Data for you automatically. Need to make 2 additional changes to ensure you stick closely with our Style Guide. We use an EditorConfig file to enforce most of the settings and this will change from time to time as the Development team tweaks it. Good news is IDEA helps with this by reading in the file for you automatically and will enforce them over local settings.

Under IDEA Settings, the following two things need to be configured if they are different than shown. First is related to Imports:
<img width="1237" height="848" alt="Imports Configuration" src="https://github.com/user-attachments/assets/93be81c5-bb44-4a64-97d7-b6269c69b335" />

And the other for Actions on Save:

<img width="920" title="Actions on Save" src="https://github.com/user-attachments/assets/ae5836c0-0938-4a37-b3cd-a31c031f6ab1" />

These two things adjusts the `import` styling at the top of the file to unify it across the entire code base and reduce the chance of errors happening due to the wrong Type being imported.

The second thing will do code cleanup on the file you're working on to ensure it matches the Code Style. This helps ensure you are following the established guide to make it easier for everyone.

To ensure everything is setup correctly, need to run the `testAll` command from MekHQ. This will perform a `cleanAll` for all three projects then run all three tests. If that succeeds, everything is in good order and you're ready to go!

Note: Warnings are to be expected but so long as no errors show up, things are fine.

<img width="575" title="Where to find the testAll Command" src="https://github.com/user-attachments/assets/98f4577f-3c19-4e81-bd30-09f519694e05" />

## Step 7: MekHQ Inspection

MekHQ makes use of some amount of runtime and reflection code use, to make sure that methods that are used show as being in use we have to teach IntelliJ inspection module to understand the custom annotations we have.

Here I show you how to specifically recognize methods annotated with @Subscribe as potentially being in use, instead of showing up marked as `unused`.

First open Settings, then Editor and inside Editor you select Inspections:

<img width="1404" alt="Screenshot 2025-04-26 at 18 29 38" src="https://github.com/user-attachments/assets/83e0c4dc-d9cb-406e-8500-931f99687e09" />

In that window you will select the search bar and write Unused, or look for the entry `Java > Declaration redundancy > Unused declaration`, click in that entry and look into the lower right corner of the window.

<img width="562" alt="Screenshot 2025-04-26 at 18 29 45" src="https://github.com/user-attachments/assets/636933f1-cf47-43c0-a71e-fe5aa2a4c1dd" />

There you can see the options pane for the Unused declaration inspection, click in the tab which says `Entry points` and there you will find the button `Annotations...`, you click on it.
 
<img width="576" alt="Screenshot 2025-04-26 at 18 29 53" src="https://github.com/user-attachments/assets/0f31257d-4f23-495f-9284-6dddfeb87be9" />

The button `Annotations...` will open a small dialog, in it you will select the top most `+` button in the top panel.

<img width="312" alt="Screenshot 2025-04-26 at 18 30 15" src="https://github.com/user-attachments/assets/841452a3-cacf-48fb-b8a5-284144c791b5" />

Write the name of the annotation we want, in this case is `Subscribe`, it will show up in the list of possible choices, select it and click `Ok`. Now click `Ok` in the dialog to finish the addition of this annotation to it, and then click `Apply` in the Settings dialog and close it by clicking `Ok`

<img width="537" alt="Screenshot 2025-04-26 at 18 30 22" src="https://github.com/user-attachments/assets/c82fa69b-e1c1-496a-98e0-10e3aa56e32a" />

<img width="312" alt="Screenshot 2025-04-26 at 18 30 28" src="https://github.com/user-attachments/assets/418994d2-046c-481a-bc9c-f94651b7c218" />

<img width="574" alt="Screenshot 2025-04-26 at 18 30 44" src="https://github.com/user-attachments/assets/72887dd7-fb9d-4715-98fa-4005bca93e79" />


Updated: 2026-04-19 - rjhancock