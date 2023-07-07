# Readings: Data file encryption

# You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
Additionally, implementing security measures like firewalls, intrusion detection systems, and regular security assessments can further enhance the preservation of the CIA triad. Ongoing training and awareness programs for employees can help foster a security-conscious culture and reduce the risk of human errors that could compromise confidentiality, integrity, or availability.



# Explain how hashing verifies data integrity using non-technical terms.

Hashing is a method used to verify data integrity, ensuring that the data has not been altered or tampered with. Here's a non-technical explanation of how hashing works:

Imagine you have a secret recipe that you want to protect and ensure that nobody modifies it without your knowledge. To do this, you create a special "recipe fingerprint" using a hashing technique.

First, you take your original recipe and feed it into a special machine called a hash function. This machine performs a series of calculations and transforms your recipe into a unique, fixed-length sequence of characters. Think of it as a digital representation of your recipe.

Now, every time you want to check if your recipe has remained unchanged, you can recreate the recipe fingerprint using the same hash function. You take the original recipe, pass it through the hash function, and generate the fingerprint again. If the recipe has not been altered, the newly generated fingerprint will match the original fingerprint you created earlier.




# How is hashing and encryption different?
Hashing:
Hashing is a one-way process that takes input data of any size and generates a fixed-length string of characters, known as a hash value or digest. The primary purpose of hashing is to verify data integrity and detect any modifications or tampering.

Encryption:
Encryption is a two-way process that converts data into an unreadable form using an encryption algorithm and a cryptographic key. The primary purpose of encryption is to protect data confidentiality by ensuring that only authorized parties can access and decipher the encrypted information.