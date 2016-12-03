Design goals:
* store encrypted private key
* decrypt private key
* securely sign data
* validate signatures
* encrypt data
* Erasure encode data (reliable storage)
* CBA so data is self-validating
* fault tolerant for data corruption
* fault tolerant for hosts taken offline
* rebuild fault tolerance for hosts permanently taken offline/data permanently missing or corrupt
* MAYBE rabin chunking to minimize duplication of data for files with small changes


High level components:
* backup/restore UI
* backup/restore web interface
* storage node
* storage node web interface

Low level components:
* adapter for storage on ftp server
* adapter for storage on Google Drive
* adapter for storage on AWS S3
* adapter for storage on custom low reliability datastore
* agent for low reliability storage in unallocated file system blocks
* agent for low reliability storage on file system
* agent to negotiate UDP hole punching

