# Introduction
AWS Service that connects on premise storage to AWS. It is a virtual/physical appliace whcih provides seamless and secure integration between on premise storage environment to AWS cloud storage solutions. 

3 types of storage gateways
* File gateway (NFS/SMB)
* Volume gateway (ISCSI)
	* Stored volumes
	* Cached volumes
* Tape gateway (Virtual tape library)

## file gateway
files store as objects in S3 buckets, accessed via NFS mount points. Ownership permisisons and timestamps are durabley stored in S3 metadata, once objects are sfere to S3 the ycan be manafed as native S3 objects. all of the features of S3 like lifecycle management, buket policies etc are still available.

## volume gateway
volume gareway presents you applications with the iscsi lock protocol. can be used as  virtual hard disk drives. data written can be async backed up to point in time snapshots and stored in cloud as EBS sapshots. the snapshots are incremental backups and are compressed to save costs.

### Stored volume 
always have a complete copy of your data locally and backing that data upto AWS.
useful for applications needing low latency access to entire data. Creates durable offiste backups in the form of EBS snapshots. supports stored volumes from 1GB to 64TB.

### cached volumes
Cahced volumes lets you use S3 as your primary data storage and allows only your frequently used data to be cahced on the storage cache. this still provides low latency access to frequently used data. allows creation of volumes upto 1GB-32TB. GW caches the data that is written to S3 and retains recently read data in the cache.

## Tape gateway
offers durable cost effective solutions to archive data in the AWS cloud. the VTL interface provides interfaces to leverage eixsting infrastructure to store data on virtual tape cartridges. Each VTL is precofngired with a media changer and tape drives. which are avaiable for eisting backup applications as iSCSI. supported by most poplular backup software. Data from VTL is archived to S3 and can be sent to glacier.

# Snowball
* 50TB
* 80TB

uses 256 bit encryption and are securely wiped after use

# Snowaball edge 
100TB storage + compute


# Snowbile
Exabyte scale data transfer service 100PB.


|Internet connections|Min days need to xfer 100TB| when to consider snowball|
|----------|--------------|-----------------|
|T3|269 days|2TB or more|
|100Mbps |120 Days|5TB or more|
|10000Mbps| 12 Days|60TB or more|