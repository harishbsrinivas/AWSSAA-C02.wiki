# Introduction
AWS Organizations helps centrally govern AWS environments as they grow and scale, Organizations helps to centrally manage billing; control access, compliance, and security; and share resources across  AWS accounts.

## Capabilities
* Consolidate billing across multiple AWS accounts
* Automate AWS account creation and management
* Govern access to AWS services, resources, and regions
* Centrally manage policies across multiple AWS accounts
* Configure AWS services across multiple accounts
* 3500 PUTS Second 

## Organization
An organization is a collection of AWS accounts that you can organize into a hierarchy and manage centrally.

## AWS account
An AWS account is a container for your AWS resources. You create and manage your AWS resources in an AWS account, and the AWS account provides administrative capabilities for access and billing.

## Master account
A master account is the AWS account you use to create your organization. From the master account, you can create other accounts in your organization, invite and manage invitations for other accounts to join your organization, and remove accounts from your organization. You can also attach policies to entities such as administrative roots, organizational units (OUs), or accounts within your organization. The master account has the role of a payer account and is responsible for paying all charges accrued by the accounts in its organization. You cannot change which account in your organization is the master account.

## member account
A member account is an AWS account, other than the master account, that is part of an organization. If you are an administrator of an organization, you can create member accounts in the organization and invite existing accounts to join the organization. You also can apply policies to member accounts. A member account can belong to only one organization at a time.

## Administrative root
An administrative root is the starting point for organizing your AWS accounts. The administrative root is the top-most container in your organization’s hierarchy. Under this root, you can create OUs to logically group your accounts and organize these OUs into a hierarchy that best matches your business needs.

## OU
An organizational unit (OU) is a group of AWS accounts within an organization. An OU can also contain other OUs enabling you to create a hierarchy. For example, you can group all accounts that belong to the same department into a departmental OU. Similarly, you can group all accounts running production services into a production OU. OUs are useful when you need to apply the same controls to a subset of accounts in your organization. Nesting OUs enables smaller units of management. For example, in a departmental OU, you can group accounts that belong to individual teams in team-level OUs. These OUs inherit the policies from the parent OU in addition to any controls assigned directly to the team-level OU.
 Organized as a hierarchical tree where objects called OUs are used to organize different accounts. The permissions are applied via policies. Policies are inherited by all children when applied to a parent node. Explicit deny overrides allow at child levels


Organizations can be setup by first going to the root account and then creating an organization and sending invitations to other accounts or create a new account.

Invitations once issued cannot be changed they will have to be deleted and reissued. Invitations expire after 15 days.

SCP is service control policies which allow and restrict access to AWS resource for certain organization units or individual accounts.

### AWS Organizations FAQs
[FAQ](https://aws.amazon.com/organizations/faqs/)