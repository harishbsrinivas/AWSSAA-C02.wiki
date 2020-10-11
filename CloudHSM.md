# Introduction
* Regional service that provides cloud based hardware security module
* Allows management of customer generated encryption keys using FIPS 140-2 Level 3 validated HSMs (FIPS level 2 requirement is to show evidence of tampering. Level 3 is to detect tampering and automatically erase/zero out HSM contents)
* Fully managed service
* Needs cloud HSM client software to manage and access HSM.
* Management Access controlled via IAM policies. Separate set of accounts need to operate the HSM itself, these accounts are created directly on the HSM via the cloud HSM management utility.
* Can offload SSL key computation to HSM module this saving CPU costs on EC2s and other resources
* Used for TDE and protection of private keys for CA
* Supports symmetric keys and asymmetric key pairs.
* Needs a VPC for CloudHSM to work. 
* Billed hourly irrespective of number of keys stored.
* Not HA by default must be setup for HA, with one HSM in each AZ.


## HSM Cluster
CloudHSM provides hardware security modules (HSMs) in a cluster. A cluster is a collection of individual HSMs that AWS CloudHSM keeps in sync. Cluster can have  1 to 28 HSMs (the default limit is 6 HSMs per AWS account per AWS Region). Adding more HSMs to a cluster provides higher performance. Spreading clusters across Availability Zones provides redundancy and high availability.

## Cloning a CloudHSM cluster to a different region
Since CloudHSM is specific to regions the easiest way to get cloudHSM cloned to another region is to first take a backup and then create a new cluster in the new region with the backup.

This is accomplished by using the  `CopyBackupToRegion`  command with the AWS command line 

```
aws cloudhsmv2 copy-backup-to-region --destination-region <destination region> --backup-id <backup ID>
{
    "DestinationBackup": {
        "CreateTimestamp": 1531742400,
        "SourceBackup": "backup-4kuraxsqetz",
        "SourceCluster": "cluster-kzlczlspnho",
        "SourceRegion": "us-east-1"
    }
}
```

## Users
A user account role Cryptographic office (CO) is created by default when the cluster is setup. This account will usually be named admin. The CO can then begin creating cryptographic users (CU) using the cloudhsm_mgmt_util utility. Note that the users within the CLoudHSM are not being managed via IAM. 



## Monitoring 
CLoudHSM integrates with 

* AWS CloudTrail for API logs
* Amazon CloudWatch Logs for HSM Audit Logs


### AWS CloudTrail for API logs
AWS CloudHSM is integrated with AWS CloudTrail, a service that records all AWS CloudHSM API calls in the AWS account. CloudTrail records these calls in log files that are delivered to a choosen Amazon Simple Storage Service (Amazon S3) bucket.

### Amazon CloudWatch Logs for HSM Audit Logs
AWS CloudHSM sends the audit logs recorded by the HSM instances to Amazon CloudWatch Logs, a service that stores, organizes, and displays log data from multiple sources.


## Comparison of KMS and CLoudHSM

||KMS|HSM|Notes|
|-----|-----|-----|-----|
|Tenancy|Shared (Multi tenant)| Dedicated (single tenant)||
|Regional| Yes| Yes||
|FIPS Level| 140-2|140-2 & 3||
|Import Keys | Yes | Yes ||
|Export Keys | No | Yes ||
|User Management| IAM | CLoud HSM Management Utility | |
Access Management | IAM | IAM | |
|Master Key| Customer Owned Master key, AWS Managed Master Key, AWS owned Master key|Master key HSM||
|Industry Standard API Support|-|	PKCS11, OpenSSL, JCE,Crypto next generation (CNG)||
|Audit capability| 	CloudTrail,Cloud Watch| CloudTrail, Cloud watch, MFA||
|AWS APIs| Yes | No | |
|VPC| KMS launched in VPC Shared with other resources| HSM launched in Dedicated VPC ||