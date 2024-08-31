# Introduction to Cryptographic Challenges: Cicada 3301
Before we delve into the vulnerabilities of cryptographic systems, let's take a moment to appreciate the fascinating world of cryptographic puzzles. One of the most intriguing examples is Cicada 3301, a series of cryptographic puzzles that has captivated the minds of many since it first appeared online in 2012.

Cicada 3301 is widely regarded as one of the most elaborate and mysterious cryptographic challenges ever created. Participants are required to solve complex puzzles involving cryptography, steganography, and internet knowledge to uncover hidden messages. The true purpose behind these puzzles remains a mystery, with some speculating it to be a recruitment tool for intelligence agencies or a secretive organization.

If you enjoy puzzles as much as I do, I highly recommend checking out the challenge for yourself at [ClevCode’s Cicada 3301](https://clevcode.org/cicada-3301/). It's a perfect way to test your cryptographic skills and dive deeper into the art of code-breaking.

# The CIA Triad
![image](https://github.com/user-attachments/assets/b1905db4-904e-44bf-975a-11919c91d7ea) Image Credit: [Reddit](https://www.reddit.com/r/cybersecurity/comments/hh7wpq/what_is_cia_triad_in_cybersecurity/)

The CIA Triad is a fundamental concept in cybersecurity, representing the three core principles that are essential to safeguarding information systems: Confidentiality, Integrity, and Availability. These principles form the bedrock of any security strategy, ensuring that data remains protected from unauthorized access, alterations, and interruptions.

## **1. Confidentiality** 
Confidentiality ensures that sensitive information is only accessible to those who are authorized to view it. This aspect of the CIA Triad is primarily concerned with protecting data from unauthorized access and breaches.

**Where Cryptography is Used:** Cryptography plays a critical role in maintaining confidentiality by encrypting data. Techniques such as encryption convert readable data (plaintext) into unreadable formats (ciphertext), making it inaccessible to unauthorized parties. For example, when sensitive data like financial records or personal information is encrypted, only individuals with the correct decryption key can access the original data.

## **2. Integrity** 
Integrity ensures that the information remains accurate, consistent, and unaltered during storage or transmission. This principle guarantees that the data received is exactly what was sent without any unauthorized modifications.

**Where Cryptography is Used:** Cryptography helps ensure integrity through the use of hash functions and digital signatures. A hash function generates a unique fixed-length string from the original data, which can be used to verify that the data has not been altered. Digital signatures further enhance integrity by providing a cryptographic assurance that a message or document has not been tampered with and originates from a verified source.

## **3. Availability** 
Availability ensures that information and resources are accessible to authorized users whenever they are needed. It focuses on maintaining the reliable operation of systems, networks, and services.

**Where Cryptography is Used:** While cryptography is not directly responsible for the availability, it supports this principle by ensuring that the integrity and confidentiality of data are maintained, which in turn contributes to the overall availability of services. Additionally, cryptographic methods can be used to authenticate users, ensuring that only legitimate users can access critical systems and resources, thereby preventing disruptions from unauthorized access.

The CIA Triad encapsulates the core objectives of any cybersecurity strategy. Cryptography is integral to both Confidentiality and Integrity, helping to protect information from unauthorized access, tampering, and other malicious activities. Understanding where and how cryptographic methods are applied within the CIA Triad is essential for building robust and resilient cybersecurity defenses.

# the States of Data
<img width="960" alt="image" src="https://github.com/user-attachments/assets/b4ec77cf-7973-45e4-86b0-a38be2f55ec0"> Image Credit: [Estuary](https://estuary.dev/data-in-motion/)

In cybersecurity, data can exist in three primary states: Data at Rest, Data in Motion, and Data in Use. Each state presents unique security challenges, and cryptography plays a vital role in ensuring the protection of data across all these states.

## **1. Data at Rest**
Data at Rest refers to data stored on a physical medium, such as hard drives, databases, or backups. It is not actively being processed or transmitted; it's simply being stored for later access.

**Cryptographic Protection:** Encryption is the key technique used to protect data at rest. By encrypting files, databases, or entire disks, unauthorized access is prevented even if the storage medium is physically compromised. For instance, if a laptop containing sensitive information is stolen, the encrypted data remains unreadable to the thief without the decryption key. Full-disk encryption (FDE) and file-level encryption are common methods employed to secure data at rest.

## **2. Data in Motion**
Data in Motion (or Data in Transit) refers to data that is actively moving from one location to another, such as over the internet, through a private network, or between devices.

**Cryptographic Protection:** Cryptography is crucial in protecting data during transmission to prevent eavesdropping, tampering, or interception by unauthorized parties. Techniques like SSL/TLS (Secure Sockets Layer/Transport Layer Security) are used to encrypt data being transmitted over networks, ensuring that even if the data is intercepted, it cannot be deciphered without the appropriate decryption key. This is particularly important for sensitive communications, such as sending emails, transferring files, or conducting financial transactions online.

## **3. Data in Use**
Data in Use refers to data that is currently being processed by an application, loaded into memory, or being actively accessed by a user or system. This state occurs when data is temporarily stored in volatile memory (like RAM) while being used by applications or during CPU processing.

**Cryptographic Protection:** Protecting data in use is more challenging compared to the other states. Cryptography can help by securing data before it is processed and after it is returned to storage, but the data must be decrypted for processing. Some advanced techniques like homomorphic encryption allow computation on encrypted data without decrypting it, though these methods are still evolving and are not yet widely implemented. Additionally, technologies like Trusted Execution Environments (TEEs) can provide secure enclaves within the CPU to protect data while it is being processed.

Cryptography is essential in securing data throughout its lifecycle, whether it is at rest, in motion, or in use. Understanding these states and the corresponding cryptographic techniques ensures that data remains protected from unauthorized access, manipulation, or disclosure, safeguarding its confidentiality, integrity, and availability.

<img width="612" alt="image" src="https://github.com/user-attachments/assets/7c651c2e-9632-416c-acd2-4c4428f9bc40"> Image Credit: [Redswitches](https://www.redswitches.com/blog/data-at-rest-encryption/)

## **1. Encryption at Rest**
* **Focus:** The primary goal is to secure stored data, ensuring that it remains safe even when not actively used. This includes data stored on hard drives, databases, or cloud storage.

* **Vulnerability:** Data at rest is vulnerable to unauthorized access or theft, especially if the storage media is lost or stolen. If the data is not encrypted, it can be easily accessed by unauthorized parties.

* **Implementation:** Encryption at rest involves using cryptographic keys and algorithms to encrypt data before it is stored. This ensures that even if the data is accessed, it remains unreadable without the decryption key.

* **Use Cases:** Commonly used for securing files, databases, and cloud-stored information. This is crucial for organizations that store sensitive information, such as financial records, personal data, or intellectual property.

* **Performance:** The impact on performance is minimal once the data is encrypted, as the encryption process is completed before the data is stored. Accessing the data requires decryption, but this is typically optimized for performance.

## **2. Encryption in Transit**
* **Focus:** Encryption in transit is concerned with protecting data while it is being transmitted between systems, such as over the internet or through internal networks.

* **Vulnerability:** Data in transit is susceptible to interception by unauthorized parties, such as during man-in-the-middle attacks. If the data is not encrypted, it can be easily captured and read by attackers.

* **Implementation:** SSL/TLS protocols are commonly used to encrypt data during transmission. These protocols establish a secure connection between the sender and receiver, ensuring that the data cannot be intercepted or tampered with during transit.

* **Use Cases:** This type of encryption is crucial for securing internet data, such as emails, file transfers, and other online communications. It ensures that sensitive information remains confidential during transmission.

* **Performance:** Encrypting and decrypting data during transmission introduces a small overhead, but it is generally manageable and optimized to ensure that the impact on performance is minimal.

## **3. Data in Use**
* **Focus:** The focus here is on preserving the security of data that is actively being processed or accessed by applications. This state is the most challenging to secure since the data must be decrypted for use.

* **Vulnerability:** Data in use is vulnerable to attacks while it is being processed, particularly if an attacker can access the system's memory or CPU. Techniques like side-channel attacks can exploit this state.

* **Implementation:** Techniques such as secure enclaves (e.g., Intel SGX) are used to create protected areas within the CPU where data can be securely processed. These enclaves ensure that data remains secure even during processing.

* **Use Cases:** Data-in-use encryption is critical for safeguarding information that applications are actively processing. This is especially important in environments where sensitive data is handled, such as financial transactions or healthcare systems.

* **Performance:** The performance impact depends on the techniques and algorithms used. Secure processing environments like enclaves can mitigate some performance issues, but ensuring data security in use often requires balancing security and performance.

This comparison highlights the importance of encryption across all stages of data's lifecycle. While each state of data presents unique challenges and requires specific cryptographic solutions, understanding these differences ensures that data remains secure whether it is stored, transmitted, or actively processed.

![image](https://github.com/user-attachments/assets/ae90cd3c-131d-44a2-b01c-f58920e1ed89) Image Credit: [Comodo](https://www.comodo.com/resources/small-business/digital-certificates-intro.php)

When you click the lock icon next to the URL in your browser, you can view the details of the secure connection between your device and the website. This connection is secured through a technology called SSL/TLS, which uses encryption to protect data as it travels across the internet.

<img width="337" alt="image" src="https://github.com/user-attachments/assets/99d86172-8420-471e-ac20-7dc22ef7a88a">

One key aspect of this security is the digital certificate. A digital certificate is like an electronic passport for the website issued by a trusted organization known as a Certificate Authority (CA). This certificate confirms the website's identity and helps to establish a secure connection.

The certificate contains details such as the issuer (the CA that issued the certificate), the validity period, and the encryption algorithms used. The purpose of the certificate is to ensure that you are indeed communicating with the intended website and not an imposter, providing a layer of trust and security in online communications.

**GTS Root R1:** This refers to the "Google Trust Services Root R1" certificate authority (CA). It is the root certificate, which is the highest authority in the chain of trust. All certificates under this root are trusted because they are verified by this CA.

**WR2:** This is an intermediate certificate authority (CA) that sits between the root CA (GTS Root R1) and the actual website certificate (`*.google.com`). WR2 is used to sign and issue the website certificate, ensuring a chain of trust from the root CA down to the final certificate.

These components ensure secure communication by establishing a trusted link from your browser to the website you're visiting, ensuring the site is authentic, and encrypting data sent.

# How does HTTPS work?

![image](https://github.com/user-attachments/assets/a1a0d65c-e183-43d8-bf46-9d7c4db5684a)









