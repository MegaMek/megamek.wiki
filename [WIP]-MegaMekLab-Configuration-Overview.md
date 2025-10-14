**WORK IN PROGRESS**

This an extended description of what all of the options in MegaMekLab do, as of version 0.50.07. 
If this article is out of date and does not cover an option in the current version of MegaMekLab, please [open an issue](https://github.com/MegaMek/megameklab/issues/new?template=null) or let us know in [our Discord server](https://discord.gg/megamek).

These options can be accessed by going to `File->Options->Configuration` from the MML menu bar. It should be noted that while some of these options affect how sheets are printed from MegaMek (using the Print Unit List button), there is no way to set them from MM. If you wish to configure how MM prints sheets, you have to configure them from MML.

# General
<img width="736" height="684" alt="image" src="https://github.com/user-attachments/assets/7358d16f-57c6-4b8f-8078-2a95cd2a4700" />

## MML Startup

This option controls what happens when you start MegaMekLab. The default is to show the MML Main UI, the pretty splash screen with buttons to create a new unit. 

You can instead tell MML to open right into a new blank unit of whatever type you wish, or attempt to open the most-recently opened unit, or restore your tabs from the last time you used MML.

The "restore tabs" option in particular is special, it attempts to recover units that you were in the middle of editing even if you didn't save them when you closed MML. **This is not guaranteed**, you should still save your work. MML closing unexpectedly due to a crash or your computer shutting off will lead to a loss of all data. 

## User Files Directory

See the documentation for the User Directory [here](https://github.com/MegaMek/megamek/wiki/Setting-Up-a-Custom-User-Data-Directory-for-MegaMek,-MegaMekLab,-and-MekHQ). In short, this lets you have a place for some common files, such as custom units, to be easily shared between different versions and installations of MegaMek suite software.

## MUL file open behaviour

This option is used when you open a .MUL file with MegaMekLab from your system's file browser, when you drag a .MUL file onto an MML window, or when you use the Print Unit List button from MegaMek. Print and Export will open the units in the Print Queue in Print or PDF Export mode, respectively. Force Builder will load the units in the Force Builder, allowing you to more easily customize the units in that force.

## Confirm application exit

If this option is set, and you hit the Close button on the last open MML window, you will get a warning asking you if you really want to close MML. Until you close MML all the way, closed tabs (and tabs in closed windows) can be recovered by pressing `Ctrl+Shift+T` or `File->Reopen last closed tab`.

## Export text in Technical Readout (TRO) format

Controls the format of units exported by the `File->Export->To Text` and `File->Export->To Clipboard` commands. You can see the difference under *Summary* and *TRO* in the Preview tab of the unit being exported.

## Bypass unsaved changes warning

Historically, certain actions would lead to all your work on a unit being lost - closing the tab, or switching unit type. Now these can both be reverted by reopening a closed tab (`ctrl+shift+T`) or by undo (`ctrl+z`). You can leave this box checked to be warned before performing these actions anyway.

## I am a member of The MegaMek Team

If this option is selected, any units you save will have a header attached stating that they are owned by The MegaMekTeam and are licensed under Creative Commons 4.0 BY-NC-SA. You should only tick this box if you are contributing data to the MegaMek project, such as if you're correcting a unit which has an error.

## GUI Scale

Makes elements of the GUI smaller or larger. This can be helpful if your screen has an unusual size or resolution and the UI is too small or taking up too much space. Try setting this slider to a position where the UI looks nice.

# Equipment Coloring

<img width="728" height="686" alt="image" src="https://github.com/user-attachments/assets/ca39ebe4-a0d4-4f17-beee-dec0e79b3dab" />

These options control the appearance of equipment in the Critical Table, and a few other places throughout the UI:

<img width="877" height="950" alt="image" src="https://github.com/user-attachments/assets/f8ce33e7-1019-4e94-b793-0dbecb0bb0c5" />

# Record Sheets and Export

<img width="729" height="682" alt="image" src="https://github.com/user-attachments/assets/5b9f83ed-3341-4252-8a21-780d1b575ada" />

## Show progress bar during printer

When printing units, create a popup window indicating the progress of the print task.

## Paper Size

The layout of sheets will change depending on if you select US Letter or ISO A4 paper size. US Letter is typically given more testing - if you encounter issues with ISO A4 issues, file issue, but also try switching to US Letter and scaling the produced sheets to fit A4 paper.

Official sheets are US Letter size.

## Font Family

The font used for most elements of a sheet. Official sheets use Eurostile, but that font isn't free. If you don't have it, we recommend Roboto, it looks nice and comes with MegaMekLab.

**Eurostile:**

<img width="484" height="648" alt="image" src="https://github.com/user-attachments/assets/e5d8fbc2-15e1-4d9e-b533-9c870da415e8" />


**Roboto:**

<img width="598" height="665" alt="image" src="https://github.com/user-attachments/assets/d680663c-5dd6-495e-b62b-d32315a73e7b" />

## Weapons Order

Tried to sort the weapons in the Weapons & Equipment Inventory based on damage or range. "Default" is a somewhat arbitrary order based on the order the weapons were loading it in, while the other options define a consistent weapon ordering.

**Range (High-Low):**

<img width="484" height="648" alt="image" src="https://github.com/user-attachments/assets/e5d8fbc2-15e1-4d9e-b533-9c870da415e8" />

**Damage (Low-High):**

<img width="595" height="781" alt="image" src="https://github.com/user-attachments/assets/9a38f82b-43d1-4e69-952c-b3f41757c7a0" />

## Use color

This setting has three options. B&W uses no color, Logo Only colors the A in the BattleTech logo in yellow, and All also colors the heat scale and CGL logo.

**B&W:**

<img width="940" height="1217" alt="image" src="https://github.com/user-attachments/assets/96c169a7-9f47-49a4-9dcd-a12096367740" />

**Logo Only:**

<img width="935" height="1213" alt="image" src="https://github.com/user-attachments/assets/a9b41b18-a7c4-4546-8427-c8c04376d8af" />

**All:**

<img width="936" height="1212" alt="image" src="https://github.com/user-attachments/assets/dc6a4369-e59f-4ddc-a6b5-ee67cf099653" />

## Heat Scale Marker

The heat scale has indicators at the heat levels where a heat effect occurs. You can control what this indicator looks like.

**Asterisk:**

<img width="49" height="609" alt="image" src="https://github.com/user-attachments/assets/74686e49-e0fa-4f30-a96c-53d32316db59" />

**Arrow:**

<img width="48" height="606" alt="image" src="https://github.com/user-attachments/assets/52571807-8d47-4145-a060-9d4c3a610004" />

## Unit name in bold font

Makes the unit name in the unit data box bold, if you like it that way.

<img width="375" height="134" alt="image" src="https://github.com/user-attachments/assets/23ab25b2-5ca4-4540-b3d7-c3429a69bbb0" />

<img width="375" height="141" alt="image" src="https://github.com/user-attachments/assets/0cb32bb4-f867-44b7-8a5d-2d99475c8216" />

## Improve table readability by shading rows

Puts a gray background behind every other row of many tables, making it easier to see which entries are on the same row. Particularly helpful for vehicle critical tables.

<img width="933" height="610" alt="image" src="https://github.com/user-attachments/assets/860aab2d-0f1f-4c0d-905a-b1005fc87c67" />

<img width="248" height="346" alt="image" src="https://github.com/user-attachments/assets/dacaaefd-017c-493f-bcfd-3fa2c42d4462" />

<img width="936" height="612" alt="image" src="https://github.com/user-attachments/assets/8759da15-7e1a-4f08-9134-66f926fb0c79" />

<img width="246" height="345" alt="image" src="https://github.com/user-attachments/assets/10ff4ea7-8c13-4813-9e59-afdf69ed9fef" />

## Print Reference Tables

Shrinks the entire sheet to fit various common tables in the margins. Note that this option is currently broken for Meks. 

<img width="933" height="1211" alt="image" src="https://github.com/user-attachments/assets/783d6193-6eb9-462d-9e90-066bb6913cfd" />

<img width="935" height="1213" alt="image" src="https://github.com/user-attachments/assets/556bf9f1-96da-49d4-81d0-f49a90ffcc58" />
