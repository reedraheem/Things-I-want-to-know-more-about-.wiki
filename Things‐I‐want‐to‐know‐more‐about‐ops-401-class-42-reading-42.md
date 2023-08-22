# Readings: Pass the Hash with Mimikatz



# Name the six credential-gathering techniques which Mimikatz is able to perform and explain how two of them work.Pass-the-ticket,Overpass-the-hash (pass-the-key),Kerberoast golden tickets,Kerberoast silver tickets,Pass-the-cache.

Pass-the-Ticket (PtT):
Pass-the-Ticket is a technique used to extract Kerberos Ticket Granting Ticket (TGT) information from memory. The attacker can use this information to create a Kerberos ticket for other services, gaining unauthorized access to resources without needing the user's password.

Overpass-the-Hash (Pass-the-Key) (Pass-the-Ticket):
Overpass-the-Hash involves using Mimikatz to replace an existing NTLM hash or Kerberos ticket in memory with the hash or ticket of an attacker's choice. This allows the attacker to authenticate as the chosen user without needing their original credentials.




# What are four ways we can defend against Mimikatz attacks. Explain how two of the mitigations can stop Mimikatz.

Credential Hygiene:

Strong Password Policies: Enforce strong password policies that encourage users to create complex and unique passwords. This makes it harder for attackers to crack or guess passwords, which are required for many of Mimikatz's techniques.

Credential Rotation: Implement regular password rotation practices to minimize the impact of compromised credentials. Frequent password changes reduce the window of opportunity for attackers to use stolen passwords effectively.

Multi-Factor Authentication (MFA):
Multi-factor authentication adds an additional layer of security by requiring users to provide multiple forms of verification before accessing resources. Even if an attacker manages to steal credentials, they would still need the second factor (e.g., a mobile app, SMS code) to successfully authenticate.

Credential Guard and Protected Processes:
Microsoft's Credential Guard is a feature available in Windows 10 and later versions that helps protect credentials from attackers like Mimikatz. It isolates and encrypts sensitive credentials in a secure container that is isolated from the rest of the system. Additionally, using Protected Processes prevents unauthorized processes from accessing the memory of critical system processes, making it harder for attackers to extract credentials from memory.

Privilege Management:

Least Privilege: Enforce the principle of least privilege, ensuring that users and processes have only the permissions necessary for their tasks. This limits the potential impact of attackers who manage to gain access to a system.

Explanation of Two Mitigations:

Multi-Factor Authentication (MFA):
MFA is effective against Mimikatz attacks because it adds an extra layer of protection beyond just passwords. Even if attackers manage to steal a user's password using Mimikatz, they would still need the second factor (e.g., a time-based code from a mobile app) to successfully authenticate. This greatly increases the complexity of the attack and reduces the impact of stolen credentials.

Credential Guard and Protected Processes:
Credential Guard and Protected Processes are specifically designed to counter Mimikatz-like attacks that target memory-based credential extraction. Credential Guard isolates and encrypts credentials in a secure environment, preventing attackers from directly accessing them in memory. Protected Processes restrict unauthorized processes from accessing memory, making it difficult for attackers to inject code into critical processes to perform credential extraction.

Reference:CHAT GPT