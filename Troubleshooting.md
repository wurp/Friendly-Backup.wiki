## ERROR - Please double check the host name in bob.dyndns.org:2827
Edit BackupConfig.properties.  Check the spelling and format of the connectioninfo for your friends.  The format should be some valid hostname or IP, followed immediately by a :, followed immediately by the port on which they're running Friendly Backup (default 2827).

If it all looks right, try pinging the hostnames you used.

## ERROR - pwd error
You didn't enter the same password you used when creating your keys.  If you haven't created any backups yet, you can try generating keys again.  See the --gen-key step in [Installation](Installation).

If you have created backups and you can't recover your password, you're hosed.  I used the strongest encryption I could find; the whole point is to make sure people who don't know your password can't access your data.

If you think you will forget your password, store it somewhere safe.

## ERROR - Edit &lt;somedir&gt;var/BackupConfig.properties and set the values appropriately (myName cannot be MyNickName).

See the "Edit BackupConfig.properties" section of [Installation](Installation).

## ERROR - Install gpg or GNU Privacy Assistant, create a key suitable for encryption & signing, and copy pubring.gpg and secring.gpg to &lt;somedir&gt;var\gnupg.

See "Install gpg" through "copy keys" in [Installation](Installation).
