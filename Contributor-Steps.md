Snap Backup Contributor Steps
=============================

#### Notes migrated from old system, WIP...

B) Verify Java and Download Code

Run Terminal (it's in /Applications/Utilities) and enter the following commands at the Unix shell prompt:
$ java -version
$ mkdir ~/projects
$ cd ~/projects

C) Get Xcode (optional)

If you plan to create the installer (see step 3B below), you need to install Xcode from the App Store.

2. Core Contributor Steps

A) Build Current Project and Verify

Open Finder --> Go to the folder ~/projects/snapbackup/src/tools --> Double-click the file build.sh.command --> Go to the folder ~/projects/snapbackup/build --> Double-click the file snapbackup.jar --> Verify that the Snap Backup application launches and works properly
B) Edit Code

The project files are under the ~/projects/snapbackup folder. Use your editor or IDE to make changes to the appropriate files.
C) Build the Project and Verify

Repeat step A above.
D) Check in Changes

$ cd ~/projects/snapbackup

In the above instructions, replace "<COMMENT>" with a short description of the changes you made.

3. Mac OS X Installer

To wrap the Mac application (~/projects/snapbackup/build/Snap Backup.app) into a native Mac OS X installer, follow these steps:

1. Using Finder, navigate to the ~/projects/snapbackup/src/installer/mac folder
1. Double-click snap-backup.pmdoc (the first time you may have to open from PackageMaker)
1. Click the Build hammer icon
1. Navigate to the ~/projects/snapbackup/build folder
1. Deselect the "Hide extension" option
1. Click the Save button

Quit PackageMaker and choose Don't Save your changes
The new installer will be at: ~/projects/snapbackup/build/SnapBackupInstaller.mpkg
