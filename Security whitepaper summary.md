
# Introduction

## Shared Security Responsibility Model

AWS is responsible for securing the underlying infrastructure that
Supports the cloud, and the customer is  responsible for anything they put on the cloud or connect to the cloud.

This shared security responsibility model can reduce the operational burden in many ways, and in some cases may even improve the default security posture without additional action on the customer's part.

|Type|Responsibility|
|-----|------------|
|Foundational Services(C,S,D,N)| AWS |
|AWS Hardware/Global infrastructure| AWS |
| AWS Managed Services | AWS(Basic security) |
|AWS IaaS (ec2, IAM, VPC) | Customer |
| Guest OS/Networking/firewall management/patching | Customer|
| Logical access control/Identity & Access management | Customer |
| Customer Data | Customer |
| Client side data encryption, Integrity & Authentication| Customer |
Server-side Encryption (FS and Data) | Customer |
Network traffic protection/encryption | Customer |


## AWS Compliance program
The IT infrastructure that AWS provides to its customers is designed and managed in alignment with security best practices and a variety of IT security standards, including:
* SOC 1/SSAE 16/ISAE 3402 (formerly SAS 70)
* SOC 2
* SOC 3
* FISMA, DIACAP, and FedRAMP
* DOD CSM Levels 1-5
* PCI DSS Level 1
* ISO 9001 / ISO 27001 / ISO 27017 / ISO 27018
* ITAR
* FIPS 140-2
* MTCS Level 3
* HITRUST

In addition to the above AWS provides IT infrastructure that is compliant with several industry specific standards, including

* Criminal Justice Information Services (CJIS)
* Cloud Security Alliance (CSA)
* Family Educational Rights and Privacy Act (FERPA)
* Health Insurance Portability and Accountability Act (HIPAA)
* Motion Picture Association of America (MPAA)


## Physical & Environmental Security
* Data centers are housed in facilities that are not branded as AWS facilities
* Physical access is strictly controlled both at the perimeter and at building ingress points
* Authorized staff must pass two-factor authentication a minimum of two times to access data center
floors. 
* All visitors are required to present identification and are signed in and continually escorted by
Authorized staff.
* AWS only provides data center access and information to employees and contractors who have a
Legitimate business need for such privileges.
* When an employee no longer has a business need for these
privileges, his or her access is immediately revoked, even if they continue to be an employee of Amazon
* All physical access to data centers by AWS employees is logged and audited routinely.

## Environmental controls
* Fire Detection and Suppression (wet-pipe, doubleinterlocked pre-action or gaseous sprinkler systems)
* Power - UPS and Generators provide backup 24/7
* Climate & Temperature - Temperature and humidity are continually monitored
* Management - continual monitoring of electrical, mechanical and life support systems and equipment.
* Storage Device decommissioning - uses NIST 800-80 guidelines for Media sanitization.


# Resources
* [Security Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/aws-overview-security-processes/aws-overview-security-processes.pdf#welcome)

