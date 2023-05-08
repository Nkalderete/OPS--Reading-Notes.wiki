### Cloud Identity and Access Management (IAM) with AWS


What were the three commands used for the attack?

- Get Credentials - First command when executed obtained security
credentials known as ****-WAF-Role account (an IAM account) for an
elevated role access AWS Web Application Firewall (WAF)
- List Buckets - Second command, when executed, used the security
credentials *****-WAF-Role account to list files and folders (aka S3 buckets)
- Download Files - Third command, when executed used the *****-WAF-Role
account to download files that were accessible by the credentials


What misconfiguration of AWS components allowed the attacker to access sensitive data?

- The attacker identified a misconfigured WAF that enabled accessing the corresponding AWS EC2 instance/
ECS task *metadata* using Server-side Request Forgery (SSRF) and call the metadata service endpoint using
http://169.254.169.254/iam/security-credentials command
The endpoint must have returned a role (according to the indictment ‘*****-WAF-Role’)

What are two of the AWS Governance practices that could have prevented such attack?

- Review all access paths and permissions from human identities or non-human identities (e.g., ec2machine) to data storages (e.g., S3 buckets). Use Cloud Infrastructure Entitlement Management (CIEM) solutions to automate the detection of over-privileged identities and over-exposed data

- Scope the permissions of each role to enable access only to the AWS resources required. The “WAF” role described above did not require access to list S3 buckets “in the normal course of business” (according to the indictment)