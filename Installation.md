**[Home](Home)** | **[FAQ](FAQ)** | **Installation** | **[Contact](Contact)**

***

## Overview
Remember, this software is currently in alpha.  The installation process is not easy yet, but I really appreciate your testing help and [feedback](Contact)!

If you already have Friendly Backup running, see [Usage](Usage).

The required steps to install are:

1. Download the zip file
1. Unzip in your desired install location
1. Install gpg
1. Generate keys with gpg
1. Copy or move the keys to the gnupg directory in Friendly Backup
1. Edit BackupConfig.properties to specify your name, directory to backup, etc.
1. Run it!

Optional steps:

* Find storage nodes (optional; we provide defaults)

## Required steps
### Download
TODO

### Unzip
Open friendly-backup.zip and drag the friendly-backup directory you find inside to your desired installation location.  On Windows, this might be your Desktop or Home directory (the parent directory of Desktop).  On Linux or Mac, this might be your home directory.

Warning!  Don't install into a directory that you want backed up, or you'll end up backing up your database of other people's backups :-)  [Obviously, this will be fixed in a future release]. 

### Install gpg
TODO

### Generate keys
TODO

### Copy keys
Copy your secring.gpg and pubring.gpg file from gpg's home to &lt;installation directory&gt;/friendly-backup/gnupg.

* For Windows, the gpg home is TODO.
* For Linux and Mac, the gpg home is ~/.gpg.

### Edit BackupConfig.properties
TODO

### Run it!

* On Windows, double click run.cmd in the installation directory.
* On Linux or Mac, go to the installation directory in a terminal and type ./run.sh

It should pop up a window asking for your password.  Enter the password you used when you created your gpg keys.

Then it should keep the window open, continuing to run.  If either of these things don't happen, see [Troubleshooting](Troubleshooting).

Otherwise, your backups have started!  For how to restore, see [Usage](Usage).

## Optional steps

### Find storage nodes
TODO
