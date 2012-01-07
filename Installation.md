**[Home](Home)** | **[FAQ](FAQ)** | **Installation** | **[Contact](Contact)**

***

## Overview
Remember, this software is currently in alpha.  The installation process is not easy yet, but I really appreciate your testing help and [feedback](Contact)!

If you already have Friendly Backup running, see [Usage](Usage).

The required steps to install are:
<br/>_Keep scrolling down to see details on each step_

1. Download the zip file
1. Unzip in your desired install location
1. Install Java enhanced encryption
1. Install gpg
1. Generate keys with gpg
1. Copy or move the keys to the gnupg directory in Friendly Backup
1. Edit BackupConfig.properties to specify your name, directory to backup, etc.
1. Run it!

Optional steps:

* Find storage nodes (optional; we provide defaults)

## Required steps
### Download
* [Friendly Backup download](http://bobbymartin.name/static/download/friendly-backup.zip)

_(Yep, it's the same download for Windows, Linux and Mac.)_

### Unzip
Open friendly-backup.zip and drag the friendly-backup directory you find inside to your desired installation location.

* On Windows, this might be your Desktop or Home directory (the parent directory of Desktop).
* On Linux or Mac, this might be your ~ (home) directory.

Warning!  Don't install into a directory that you want backed up, or you'll end up backing up your database of other people's backups :-)  [Obviously, this will be fixed in a future release]. 

### Install Java enhanced encryption
By default, Java puts limits on the maximum key length you can use.  This step removes that key length restriction.

It's not strictly necessary to remove the key length restriction, but these instructions assume that you have done so, and your data will be more secure if you do.

Just download the files from [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jce-6-download-429243.html) and replace the two files inside Java as described on the download page.

### Install gpg
I'm using version 1.4.9, but other 1.4 or 2.0 versions should work too.

* [Windows download](http://gnupg.org.favoritelinks.net/binary/gnupg-w32cli-1.4.9.exe)
* Linux: Install package 'gpg'
* [Mac download site](http://www.gpgtools.org/)

### Generate keys
Run "gpg --gen-key".  You should select a key option that can be used for signing and encrypting; for me this was option 1, DSA and Elgamal.

* You can use the default keysize
* Enter your name (or a nickname) [*remember this; you'll need to enter it into BackupConfig.properties*]
* Enter your email address
* Enter a comment if you like.  (Perhaps "key for friendly backup").
* Enter 'O' to indicate your parameters are all correct.
* Enter a passphrase.  [*remember this; you'll need to enter it each time you start Friendly Backup*]

Anyone (and only someone) who has your passphrase and a copy of your secret keyring (secring.gpg) will be able to access your backed up files.

### Copy keys
Copy your secring.gpg and pubring.gpg file from gpg's home to &lt;installation directory&gt;/friendly-backup/gnupg.

* For Windows, the gpg home is TODO.
* For Linux and Mac, the gpg home is ~/.gpg.

### Edit BackupConfig.properties
On the line

    myName=MyNickName

change MyNickName to be the name you used when creating your gpg keys (or a portion of the name, e.g. it's OK to use 'bobby' or 'bob' if you typed 'bobby martin' as your name).

You can also optionally change other parameters; see [Configuring](Configuring).


### Run it!

* On Windows, double click run.cmd in the installation directory.
* On Linux or Mac, go to the installation directory in a terminal and type ./run.sh

It should pop up a window asking for your password.  Enter the password you used when you created your gpg keys.

Then it should keep the window open, continuing to run.  If either of these things don't happen, see [Troubleshooting](Troubleshooting).

Otherwise, your backups have started!  For how to restore, see [Usage](Usage).

## Optional steps

### Find storage nodes
TODO
