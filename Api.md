The Friendly Backup datastore is intended to be useful for much more than backup.  The datastore is a secure, distributed universally accessible for either read or write, and handles both encryption and signing of data.

And... I just realized I haven't exposed all the important high level functionality in a facade.  TODO Bobby - refactor the following into one convenient interface:
* getSecureIdentity(password)
* saveData(label, data, identity, leasePeriod)
* signAndSaveData(label, data, identity, leasePeriod)

And the following into an "advanced interface":
* createLease
* saveImmutableData
* ...