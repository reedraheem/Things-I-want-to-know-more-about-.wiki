Readings: Sniffing and Evasion

# Explain a Sniffing attack using non-technical terms.
Imagine you're in a coffee shop, and you're having a conversation with your friend about your weekend plans. Unbeknownst to you, there's someone sitting at a nearby table with really good hearing, and they can hear everything you're saying.In the digital world, a sniffing attack is a bit like that eavesdropping person in the coffee shop. Instead of listening to spoken words, it involves a person or a piece of software secretly listening to the conversations between computers or devices on a network. They're not supposed to be part of the conversation, but they're listening in to see if they can catch any sensitive information like passwords, personal messages, or important data.



# What are the two types of sniffing attacks and what are some pros and cons of each approach?

Passive sniffing involves the unauthorized monitoring of network traffic without actively altering or injecting any data into the network. It's like quietly listening in on conversations without participating. Passive sniffing attackers typically use tools to capture and analyze data as it flows through the network.

Pros:

Stealthy: Passive sniffing is less likely to be detected since it doesn't actively interfere with the network traffic.

Lower Risk: Since it doesn't involve altering the data, there's less risk of disrupting network operations.

Data Collection: It's effective for collecting information about network behavior, usage patterns, and vulnerabilities.


Cons:

Limited Control: Passive sniffing doesn't allow attackers to actively manipulate data, so they can't perform actions like injecting malicious code.

Visibility Limitations: It can only capture data that is sent in an unencrypted format. Encrypted data remains secure from passive sniffers.

Detection Possibility: While harder to detect, skilled administrators might still notice abnormal network behavior caused by data interception.




# How does encryption protect traffic against sniffing attacks?
Protection from Sniffing Attacks: When you use encrypted connections, even if someone intercepts the data while it's traveling across the network, all they see is the scrambled ciphertext. Without the decryption key, they can't make sense of the data. This effectively blocks eavesdroppers, including potential attackers conducting sniffing attacks, from understanding the sensitive information being transmitted.

In essence, encryption transforms your data into a secret code that only the intended recipient can decipher. This security layer makes it incredibly challenging for attackers to conduct successful sniffing attacks, as even if they capture the data, it's practically useless without the decryption key.