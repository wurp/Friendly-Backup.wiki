Welcome to the Friendly-Backup wiki!

## Warning
This software is currently in ALPHA.  Basic backup and restore work, but it is NOT user friendly and NOT thoroughly tested.

## What it does now
You point Friendly Backup at a directory, and at some other computers running Friendly Backup, and it backs up your data to those computers each night.  Your data is encrypted using standard public key encryption algorithms.  The data is encoded and split across all the storage nodes in such a way that the data stored is 50% larger than the data backed up, but only 2/3 of the stored data is necessary to restore the original.

The upshot is that you get distributed, offsite backups.  Your data (including filenames) are opaque to anyone without your password and private key, and as long as 2/3 of the storage nodes are available, you can recover your backups.  If you and your friends form a circle, backing up to one another's computers, and you each want to back up 8 gigs of data, you each will end up devoting about 12 gigs of space to storing backups.

## Caveats with the current version
* while the encryption algorithm is standard (RSA and CAST5), new encryption code should always be examined and tested before you trust it with sensitive data
* you have to manually configure the port and IP or hostname of the computers where your backups get stored
* the way you initiate a restore is by manually creating a file 'restore.txt' in the directory where FB is running :-)
* FB doesn't generate public/private key pairs yet - you have to use gpg or Gnu Privacy Assistant
* the only UI is to ask you for your private key passphrase each time you start the backup service
* you have to manually start the backup service each time after you log off or reboot your computer
