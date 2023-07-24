# Readings: Malware Detection with YARA Rules


# What is the main goal of Threat Hunting and how is it different from traditional threat monitoring?
Threat hunting is a proactive approach, while threat detection is an active approach. That means threat hunters do not rely on already-known attack patterns or wait until a security alert on a potential data breach occurs. Rather, they seek out threat patterns not usually caught by normal security tools.


# What are the four types of YARA rules and what does each one of them use to identify and classify malicious software?
String-based Rules:These are the most common and straightforward type of YARA rules.
They use strings or sequences of characters that are unique to a particular malware family or behavior.
These strings could be plaintext strings, hexadecimal values, or regular expressions.
When YARA scans a file or memory, it looks for these specific strings to determine if the file matches the rule's criteria.

File-based Rules:File-based rules focus on analyzing the binary structure or characteristics of a file.
They use specific features or metadata found within the file, such as header information, file size, checksums, or resource sections.
This type of rule is helpful when certain file attributes are common among specific malware families or when the same malicious code is embedded in multiple files.

Hash-based rules: These rules use cryptographic hashes to identify malware. A cryptographic hash is a unique representation of the contents of a file, and if any part of the file changes, the hash will also change. Hash-based rules can be used to detect malware that has been modified or disguised in an attempt to evade detection.

Network-based rules: These rules use network traffic data, such as IP addresses or ports, to identify malware. For example, you might use a network-based rule to detect malware that is communicating with a specific IP address or port.



# How are YARA rules similar to how Antivirus programs detect malicious software?
Signature-Based Detection: YARA rules and AV programs employ signature-based detection methods. YARA rules are essentially signatures written in a specific syntax, while AV programs maintain a signature database containing known malware patterns. Matching against these signatures helps identify potentially malicious files.Malware Identification: Both YARA rules and AV programs are used to detect and identify malicious software, providing a first line of defense against cyber threats.