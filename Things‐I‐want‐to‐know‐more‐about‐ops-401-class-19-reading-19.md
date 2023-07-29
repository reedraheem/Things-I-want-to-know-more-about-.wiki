# Readings: Cloud Detective Controls


# What are some of the IoCs that GuardDuty can detect?
Unauthorized Access: Guard Duty can detect suspicious or unauthorized access attempts to AWS resources, such as AWS Management Console logins from unusual IP addresses or regions.

IAM Policy Violations: It can identify changes to Identity and Access Management (IAM) policies that may grant overly permissive access to resources.

EC2 Instance Behavior: Guard Duty can detect unusual activity on Amazon Elastic Compute Cloud (EC2) instances, such as communication with known malicious IP addresses or domains.

DNS Data Exfiltration: It can identify DNS requests that might be indicative of data exfiltration or communication with malicious domains.

Cryptojacking: Guard Duty can detect suspicious activity related to cryptocurrency mining, which might indicate the presence of cryptojacking malware.



# What are some of the data sources which GuardDuty can use?

A few data sources that Guard duty uses:

AWS CloudTrail Logs: Guard Duty can analyze AWS CloudTrail logs, which provide a record of API activity in an AWS account. CloudTrail logs contain valuable information about actions taken on resources, including API calls, user identity, source IP address, and more.

Amazon VPC Flow Logs: VPC (Virtual Private Cloud) Flow Logs capture information about the network traffic going to and from network interfaces in an Amazon VPC. Guard Duty can use this data to detect suspicious network traffic and potential security threats.

DNS Logs: DNS (Domain Name System) logs provide information about DNS queries and responses made by resources within an AWS environment. Guard Duty can analyze these logs to identify potentially malicious domain names or suspicious DNS activity.

VPC Flow Logs DNS Logging: In addition to standard VPC Flow Logs, Guard Duty can also analyze DNS query logs within VPC Flow Logs. This allows it to detect suspicious DNS requests made by resources in the VPC.




# How does Guard Duty use access behavior to spot potential malicious activity?
 
Here are a few ways that uses Guard duty access behavior to spot potential malicious activity: 
 
User and Entity Behavior Analytics (UEBA): Guard Duty employs UEBA techniques to establish a baseline of normal behavior for users, roles, and other entities within the AWS environment. It monitors activities such as API calls, console logins, and data access to understand typical behavior. By learning what is normal, Guard Duty can detect deviations or anomalies that might indicate malicious activities.

Abnormal User Activities: Guard Duty looks for unusual access patterns by users or roles, such as accessing resources they haven't interacted with before, attempting to escalate privileges, or accessing resources from atypical IP addresses or geographic locations.

AWS Management Console Login Attempts: Guard Duty tracks login attempts to the AWS Management Console. If it detects a high number of failed login attempts or login attempts from suspicious IP addresses, it can raise alerts for potential brute-force attacks.

Unusual API Call Volumes: Guard Duty analyzes the frequency and volume of API calls made to various AWS services. A sudden surge in API calls or an unusual number of requests to specific services could indicate potential attempts to exfiltrate data or perform unauthorized actions.