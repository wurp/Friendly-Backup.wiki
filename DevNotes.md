http://stackoverflow.com/questions/68113/how-to-create-a-windows-service-from-java-app

http://joeyh.name/blog/entry/PoW_bucket_bloom/

https://netbeans.org/kb/articles/javase-deploy.html

Similar project, piggyback? https://github.com/christophetd/duplicacy-autobackup

FreeNet? DHT

Every node attempts to be a UDP NAT-spanning handshake server.

Use free space as bonus storage. Preallocate enough space to ensure coverage of customer's backup.

Send in anonymous list of file hashes (or block hashes?) and accumulate them (where?). Identify commonly held files. Store all other files with full encryption, and provide anonymous access to commonly held files w/o counting against storage and w/o storing them with full encryption (only self-signed encryption). Issue: providing free access to download commonly held files. Figure out way to secure ACLs without leaking identity of retriever. Solution: just generate random password to access file, store it encrypted under the accessor's id.

Compose together hosts which aren't always available to make a unit with a standard SLA. I.e. lump together N hosts so that at least M of them are available 90% of the time. Treat them as one unit. Every block stored on that unit gets FECed into one piece for each host so that M pieces are enough to reconstitute the original.

# Network architecture
## Design diagram
```mermaid
graph TB
    subgraph "User A's Computer"
        A_DHT[DHT Node]
        A_Backup[Backup Software]
        A_Store[(DHT Datastore)]
        A_DHT --- A_Store
        A_DHT --- A_Backup
    end

    subgraph "User B's Computer"
        B_DHT[DHT Node]
        B_Backup[Backup Software]
        B_Store[(DHT Datastore)]
        B_DHT --- B_Store
        B_DHT --- B_Backup
    end

    subgraph "User C's Computer"
        C_DHT[DHT Node]
        C_Backup[Backup Software]
        C_Store[(DHT Datastore)]
        C_DHT --- C_Store
        C_DHT --- C_Backup
    end

    Internet((Internet))

    STUN1[STUN/TURN Server 1]
    STUN2[STUN/TURN Server 2]
    STUN3[STUN/TURN Server 3]

    A_DHT <--> |NAT Traversal| Internet
    B_DHT <--> |NAT Traversal| Internet
    C_DHT <--> |NAT Traversal| Internet

    Internet <--> STUN1
    Internet <--> STUN2
    Internet <--> STUN3

    A_DHT <-.-> |Peer Connection| B_DHT
    B_DHT <-.-> |Peer Connection| C_DHT
    C_DHT <-.-> |Peer Connection| A_DHT

    classDef computer fill:#f9f,stroke:#333,stroke-width:2px;
    classDef dht fill:#9ff,stroke:#333,stroke-width:2px;
    classDef backup fill:#ff9,stroke:#333,stroke-width:2px;
    classDef datastore fill:#f96,stroke:#333,stroke-width:2px;
    classDef stun fill:#9f9,stroke:#333,stroke-width:2px;
    classDef internet fill:#ccc,stroke:#333,stroke-width:2px;

    class A_DHT,B_DHT,C_DHT dht;
    class A_Backup,B_Backup,C_Backup backup;
    class A_Store,B_Store,C_Store datastore;
    class STUN1,STUN2,STUN3 stun;
    class Internet internet;
```

# Data transform pipeline
## Design diagrams
```mermaid
graph LR
    File[Input File] --> Rabin[Rabin Chunking Transformer]
    Rabin --> |Multiple chunks| Compress[Compression Transformer]
    Compress --> Erasure[Erasure Generation Transformer]
    Erasure --> |Multiple chunks| CBA[Content-Based Addressing]
    CBA --> DHT[(DHT)]

    classDef default fill:#f9f,stroke:#333,stroke-width:2px;
    classDef file fill:#ff9,stroke:#333,stroke-width:2px;
    classDef dht fill:#9ff,stroke:#333,stroke-width:2px;
    
    class File file;
    class DHT dht;
```
# Components:
## Downloaders:
Signature checker. Mandatory.
UDP client for downloading. Mandatory.
Hashcode calculator. Mandatory.

## Uploaders:
FEC calculator. Mandatory.
UDP client for uploading. Mandatory.
Signer. Mandatory.
Hashcode calculator. Mandatory.


## Storage nodes:
Interface for unreliable storage. Optional.
TCP server for NAT penetrating UDP handshakes. Optional.
UDP download API. Mandatory.
Interface for reliable storage. Mandatory.
DHT participation. Mandatory.
Signature checker. Mandatory.
Hashcode validator. Mandatory.
Lease checker. Mandatory.

# Read the code for:
* git
* a bittorrent implementation
* https://github.com/datproject/docs/blob/master/papers/dat-paper.md