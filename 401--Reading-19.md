### Cloud Detective Controls



What are some of the IoCs that GuardDuty can detect?

- Malicious IP addresses, Anomoulous behavior, Malware, Compromised credentials, Suspicious network traffic

What are some of the data sources which GuardDuty can use?

- VPC Flow logs, DNC logs, AWS Cloud Trail logs, AWS Cloud Watch logs, Threat intelligence feeds

How does GuardDuty use access behavior to spot potential malicious activity?

- GuardDuty uses access behavior analysis to spot potential malicious activity by monitoring AWS CloudTrail logs and identifying unauthorized or unusual API calls. It looks for patterns of activity that deviate from normal usage, such as a user accessing a resource they don't typically access or performing actions outside of their regular working hours. GuardDuty can then alert administrators to potential security threats, allowing them to take action before any damage is done.