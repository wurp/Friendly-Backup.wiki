**Home** | **[FAQ](wiki/FAQ)** | **[Installation](wiki/Installation)** | **[Contact](wiki/Contact)**

***

## Warning
This software is currently in ALPHA.  Basic backup and restore work, but it is NOT user friendly and NOT thoroughly tested.

Interest in the final vision will determine whether this project gets the love it needs to reach that vision.  Please let me know what features you'd like to see next at bobbymartin2@gmail.com.

## What it does now
You point Friendly Backup at a directory, and at some other computers running Friendly Backup, and it backs up your data to those computers each night.  Your data is encrypted using standard public key encryption algorithms.  The data is encoded and split across all the storage nodes in such a way that the data stored is 50% larger than the data backed up, but only 2/3 of the stored data is necessary to restore the original.

The upshot is that you get distributed, offsite backups.  Your data (including filenames) are opaque to anyone without your password and private key, and as long as 2/3 of the storage nodes are available, you can recover your backups.  If you and your friends form a circle, backing up to one another's computers, and you each want to back up 8 gigs of data, you each will end up devoting about 12 gigs of space to storing backups.

## Final vision
The current final vision is that you install Friendly Backup, tell it your email address and set up a password, and it just starts doing nightly backups with no configuration needed.

The basic install will have to make some assumptions:

* some standard set of directory trees would be backed up, e.g. "C:\Documents and Settings" or "/home/yourname/"
* some standard amount of space would have to be allocated, e.g. 12 gigs of space allocated, and no more than 8 gigs of local data backed up
* your data would be distributed to other FB computers based on analysis of how reliable each FB computer is


You will have some additional options.  You will be able to:

* change which directories are backed up
* blacklist some files or directories so they are not backed up
* set some directories to be backed up with minimal encryption (as opposed to the default full encryption), which would mean you could share storage with other people backing up those same files.  Those files would be mostly "free", taking up much less space from your backup.
* change how much space to allocate for backup, which also changes how much space you back up
* change which FB computers you back up to, e.g. backing up only to friends' computers, or backing up to some service that guarantees your data will continue to be available.
* choose how many revisions to store of each directory
* let computers "piggyback" off storage made available by one of your computers running FB.  For example, if you have a laptop that is often offline, you can have a desktop that offers FB storage, then let the laptop piggyback off the desktop so the laptop can back data up even though it is unreliable as a storing computer.
* backup your android phone

Some new features come with the final vision:
* You'll only "pay" for backing up data that's unique to you. If other people back the same files as you, it's deduplicated. So the 8 gig of backup space you get really only gets taken up by unique files you have, not things like movies, your operating system, installed applications, etc.

## Why do I want it?
[Why](wiki/Why)

## API
The Friendly Backup datastore is intended to be useful for much more than backup.  The datastore is a secure, distributed universally accessible for either read or write, and handles both encryption and signing of data.  See the [API](wiki/API) for how to use the datastore for your application.

## Caveats with the current version

* while the encryption algorithm is standard (RSA and CAST5), new encryption code should always be examined and tested before you trust it with sensitive data
* you have to manually configure the port and IP or hostname of the computers where your backups get stored
* the way you initiate a restore is by manually creating a file 'restore.txt' in the directory where FB is running :-)
* FB doesn't generate public/private key pairs yet - you have to use gpg or Gnu Privacy Assistant
* the only UI is to ask you for your private key passphrase each time you start the backup service
* you have to manually start the backup service each time after you log off or reboot your computer
* it doesn't yet delete old files that were changed or removed since previous backups
* installation is manually unzipping to the destination location then manually editing a properties file
* there is no restriction on how much of your hard drive your friends can use up with their backups - you just have to trust the people that you tell about your FB IP & port

[DevNotes](DevNotes)