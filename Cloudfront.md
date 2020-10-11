# Introduction
Cloud front is a CDN. It is global and not region specific. Systems of distributed servers used to serve content from a server that is geographically closer to the user. Can be used to deliver your entire website including dynamic, static, streaming and interactive content.

## Edge location
Set of disturbed servers where the content is hosted.This can be separate from an AWS Region

## Origin
This is the origin of all the files and data the CDN will distribute. The origin can be an S3 bucket, EC2 and ELB or route53

## Distribution
a collection of edge locations

Two types of Distributions
* Web distribution - used for web sites
* RTMP - used for videos and streaming content

## TTL
TTL is time to live and is the time after which the objects are invalidated

## Security

### Access control
* Signed URLs - 1 file = 1 URL
* Signed cookies - 1 cookie = Multiple files

Attach a policy that specifies (OAI) origin access identity
* URL expiration
* IP addresses
* Trusted signers (which AWS accounts are allowed to create the signed URLs)
 
 The KP used to sign URLs is account wide and is managed by the root user.

### Firewall
can enable AWS WAF in front of CDN to further throttle calls from malicious IPs

## Charges
* Based on bandwidth used to serve the content
* Charged when you invalidate content before the TTL expires

