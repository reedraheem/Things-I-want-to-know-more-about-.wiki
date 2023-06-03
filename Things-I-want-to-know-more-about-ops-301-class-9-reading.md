# Readings: Traffic Mirroring


# What are the differences between SPAN and TAP?
Traffic Capture:

SPAN: SPAN captures network traffic by duplicating packets from specific switch ports and forwarding them to a monitoring port. It allows the monitoring device to analyze the copied traffic without interrupting the original network flow.

TAP: TAP provides a complete copy of network traffic, including all packets passing through the monitored link. It captures both transmitted and received packets, providing a full picture of network communication. TAPs do not alter the original traffic or introduce any latency.


# What types of network devices can support network traffic mirroring?
Network Switches: Switches are commonly used devices that support traffic mirroring. They typically offer SPAN (Switched Port Analyzer) or RSPAN (Remote SPAN) features, which allow for the configuration of source ports and a destination port where the mirrored traffic is sent. Switches can mirror traffic from multiple ports to a single destination port or mirror traffic from specific VLANs.

Routers: Some routers offer traffic mirroring capabilities. They can mirror traffic from specific interfaces or subinterfaces to a monitoring port. Routers with advanced monitoring features often provide the ability to capture traffic based on specific criteria, such as source/destination IP addresses or protocols.

Network Load Balancers: Load balancers can also support traffic mirroring functionality. They can mirror traffic going through the load balancing process to a monitoring port, allowing the analysis of network traffic for troubleshooting, performance monitoring, or security purposes.

Network TAPs: Test Access Points (TAPs) are purpose-built devices designed specifically for network traffic monitoring. TAPs are placed inline with the network link, and they passively copy and forward all traffic without introducing any latency or interference. They are not part of the network infrastructure, making them versatile for use with any network device.

Wireless Access Points (WAPs): Some wireless access points provide traffic mirroring capabilities. They can mirror wireless network traffic, allowing network administrators to analyze wireless traffic for troubleshooting or monitoring purposes.

Network Security Appliances: Network security appliances, such as intrusion detection systems (IDS) or network monitoring tools, often support traffic mirroring. They can be connected to a switch or router and configured to capture and analyze mirrored traffic for security monitoring and threat detection.



# How can network traffic mirroring be used for network security?
Network traffic mirroring, also known as port mirroring or network traffic monitoring, is a valuable tool for network security. It allows network administrators to capture and analyze network traffic in real-time, providing insights into potential security threats and helping in the detection, investigation, and prevention of security incidents. 



# Are there any legal or ethical considerations when using network traffic mirroring?

Yes there are legal or ethical considerations when using network traffic mirroring and here are a few of them:

Legal Compliance: It is crucial to ensure that network traffic mirroring practices comply with applicable laws and regulations, including privacy and data protection laws. Different jurisdictions have different legal requirements and restrictions regarding the monitoring and interception of network traffic. Organizations should be aware of and comply with these laws, obtaining necessary consent and permissions as required.

Privacy Protection: Network traffic mirroring involves capturing and analyzing network communications, which may include sensitive information about individuals or organizations. It is important to implement appropriate privacy measures to protect the confidentiality and integrity of the captured data. Access to the mirrored traffic should be restricted to authorized personnel, and proper data security measures should be in place to prevent unauthorized access or data breaches.

Data Retention and Destruction: Organizations should establish clear policies regarding the retention and destruction of mirrored network traffic data. Retaining data for longer than necessary or without a valid reason may raise privacy concerns. It is important to define retention periods based on legal requirements, security needs, and operational purposes. When data is no longer needed, it should be securely deleted to prevent unauthorized access.

