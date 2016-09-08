http://stackoverflow.com/questions/68113/how-to-create-a-windows-service-from-java-app

https://netbeans.org/kb/articles/javase-deploy.html

FreeNet? DHT

Every node attempts to be a UDP NAT-spanning handshake server.

Use free space as bonus storage. Preallocate enough space to ensure coverage of customer's backup.

Send in anonymous list of file hashes (or block hashes?) and accumulate them (where?). Identify commonly held files. Store all other files with full encryption, and provide anonymous access to commonly held files w/o counting against storage and w/o storing them with full encryption (only self-signed encryption). Issue: providing free access to download commonly held files. Figure out way to secure ACLs without leaking identity of retriever. Solution: just generate random password to access file, store it encrypted under the accessor's id.

Compose together hosts which aren't always available to make a unit with a standard SLA. I.e. lump together N hosts so that at least M of them are available 90% of the time. Treat them as one unit. Every block stored on that unit gets FECed into one piece for each host so that M pieces are enough to reconstitute the original.