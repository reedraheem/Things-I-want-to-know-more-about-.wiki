# Readings: Cloud Identity and Access Management (IAM) with AWS

Reading
[Lessons Learned from the Capital One Data Breach (PDF)](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)


# What were the three commands used for the attack?
Get Credentials - First command when executed obtained security credentials known as ****-WAF-Role account (an IAM account) for an
elevated role access AWS Web Application Firewall (WAF).List Buckets - Second command, when executed, used the security
credentials *****-WAF-Role account to list files and folders (aka S3 buckets).Download Files - Third command, when executed used the *****-WAF-Role
account to download files that were accessible by the credentials.




# What misconfiguration of AWS components allowed the attacker to access sensitive data?
The attacker identified a misconfigured WAF that enabled accessing the corresponding AWS EC2 instance/ECS task *metadata* using Server-side Request Forgery (SSRF) and call the metadata service endpoint using http://169.254.169.254/iam/security-credentials command.






# What are two of the AWS Governance practices that could have prevented such attack?
Ensure each application, EC2 instance, or autoscaling group has its own IAM role. Do not share roles across unrelated applications.Scope the permissions of each role to enable access only to the AWS resources required.The “WAF” role described above did not require access to list S3 buckets “in the normal course of business” (according to the indictment).	 	
	 
	 