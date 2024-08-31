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

# How does HTTPS Work?

![image](https://github.com/user-attachments/assets/a1a0d65c-e183-43d8-bf46-9d7c4db5684a) Image Credit: [ByteByteGo](https://www.youtube.com/watch?app=desktop&v=j9QmMEWmcfo)

Let's dive into how HTTPS works by breaking down the process shown in the diagram:

1. **TCP Handshake**: This is the initial step where the client and server establish a connection, setting up the necessary channels for communication.
2. **Certificate Check**: The server sends its SSL/TLS certificate to the client, who checks this certificate against trusted Certificate Authorities (CAs) to verify the server's identity.
3. **Key Exchange**: Using asymmetric encryption, the client and server securely exchange a session key. This key will be used to actually encode the data.
4. **Data Transmission**: Once the session key is agreed upon, all data transmitted between the client and server is encrypted using symmetric encryption, ensuring both confidentiality and efficiency.

In this setup, asymmetric encryption is used to securely exchange the session key, while symmetric encryption is used for bulk data transfer due to its speed. The session key is what allows for secure communication without requiring the heavy computation that asymmetric encryption would entail for all data.

## **Understanding SSL Certificates**

![image](https://github.com/user-attachments/assets/7c0fe924-59ef-46ef-953e-23034f1c26e9) Image Credit: [Coalition](https://coalitiontechnologies.com/blog/ssl-certificates-for-websites-what-are-they-and-do-you-need-one)

As we’ve seen in the diagram, the process of establishing a secure connection using SSL certificates involves several key steps. First, when you type an HTTPS URL into your browser, you’re asking the website’s server to create a secure connection.

The server then sends its SSL certificate along with a public key to your browser. This SSL certificate acts as a digital passport, verifying the server’s identity and ensuring that the connection is trustworthy.

Next, your browser examines this certificate. It checks whether the certificate has been issued by a trusted Certificate Authority (CA), such as Symantec, DigiCert, or Let's Encrypt. This step is crucial because it helps confirm that the website you’re visiting is genuine and hasn’t been tampered with.

Once the certificate is verified, your browser generates a session key, a temporary encryption key that will be used for the duration of your visit to the website. This session key is encrypted with the server's public key, ensuring that only the server can decrypt it with its private key.

After the server decrypts the session key, both your browser and the server share this secret session key. This key is used to encrypt all the data transmitted between your browser and the server during your session. This means that even if someone intercepts the data, they won’t be able to read it without the session key.

Finally, this secure communication allows you to safely exchange sensitive information, such as login credentials or credit card details, knowing that your data is protected from prying eyes.

![image](https://github.com/user-attachments/assets/4f2c966c-447d-4f19-a79e-f173b67691dc) Image Credit: [Security Boulevard](https://securityboulevard.com/2023/10/what-is-ssl-tls/)

**What is SSL?**
SSL (Secure Sockets Layer) is the original protocol developed to secure data transmitted over the internet. It provides encryption, ensuring that the data exchanged between your web browser and the server remains private.

**What is TLS?**
TLS (Transport Layer Security) is the successor to SSL. It offers more robust security and encryption methods, addressing vulnerabilities found in SSL. Though they are often used interchangeably, TLS is the protocol in use today.

**What is a Handshake?**
The "handshake" refers to the initial exchange between a client (like your web browser) and a server when they first connect. During this process, they agree on encryption methods, authenticate each other, and securely exchange a session key used for encrypting the data transfer.

**Differences Between SSL and TLS:**

1. **Security**: TLS is more secure than SSL, incorporating improved encryption algorithms and key exchange methods.
2. **Performance**: TLS generally offers better performance, with more efficient processing of encrypted data.
3. **Compatibility**: SSL is now outdated and vulnerable, while TLS is the standard protocol supported by modern web browsers and servers.

**Why and How Do We Use Them?**
We use SSL/TLS daily when accessing websites, sending emails, or performing online transactions. Whenever you see "https://" in your browser’s address bar, TLS is likely protecting your data, ensuring that any sensitive information (like credit card details) is securely transmitted. These protocols are essential for maintaining privacy, security, and trust on the internet.

<img width="393" alt="image" src="https://github.com/user-attachments/assets/6261b8d4-064e-4642-8540-3c7320e0a07d"> Image Credit: [A10 Networks](https://www.a10networks.com/glossary/key-differences-between-tls-1-2-and-tls-1-3/)

Alright, let's break down the process shown in the slides using a simple analogy:

Imagine you want to send a very private letter to a friend, but you’re worried that someone might intercept it. To solve this, you and your friend have special locks and keys that ensure only you two can open the letter.

1. **Client Hello (Your friend saying “Hi”)**: First, your friend sends you a message saying “Hello.” In this message, your friend tells you the type of lock they have and a few other things like what methods can be used to compress the letter.
2. **Server Hello (You saying “Hi” back)**: You reply with “Hello” as well. You also tell your friend which lock you’re going to use and send over your version of the lock.
3. **Server Certificate (Proving you’re trustworthy)**: You send your friend a certificate that proves you’re really who you say you are. This certificate is like a badge that says, “Yes, this person is the real deal!” It’s given to you by a trusted third party.
4. **Server Key Exchange (You sending a key)**: Now, you use the key to lock the letter, but here’s the trick: the key is created using a mix of your private information and your friend’s public information. This makes the key super strong and hard for anyone else to figure out.
5. **Server Hello Done (You’ve finished your part)**: You let your friend know you’re done with your side of things.
6. **Client Key Exchange (Your friend sending their key)**: Your friend does the same thing on their side. They create a key and send it back to you.

**Client Key Exchange:**

In this phase, the client shares its public key with the server. This key exchange is essential because it allows both parties to generate a shared secret key to encrypt the session data.

**Client Encryption Keys Calculation:**

Both the client and server now use their private keys and the received public keys to calculate the shared encryption key. This key is crucial for securing the communication.

**Client Change Cipher Spec:**

The client notifies the server that all subsequent messages will be encrypted using the newly generated keys.

**Client Handshake Finished:**

The client sends a final message to the server, indicating that the handshake process on its end is complete and all communication will now be encrypted.

**Server Encryption Keys Calculation:**

Similarly, the server calculates the encryption keys using the shared secret, ready to start secure communication.

**Server Change Cipher Spec:**

The server, like the client, switches to the encrypted mode for all subsequent messages.

**Server Handshake Finished:**

The server signals that it has also completed the handshake, and all communication from this point will be encrypted.

**Client Application Data:**

This is where the actual communication happens. The client sends encrypted data to the server.

**Server Application Data:**

The server responds with encrypted data as well.

**Client Close Notify:**

Finally, when the communication is finished, the client notifies the server that it is closing the secure session.

This entire process ensures that the data exchanged between the client and server is secure and protected from potential eavesdroppers. The use of encryption keys derived from the exchange ensures that even if someone intercepts the data, it remains unreadable without the proper decryption keys.

Now, both of you have shared enough information securely to start sending messages back and forth that only you two can read. This process of exchanging keys is called the "handshake," and it ensures that your communication remains private.

By the end of this process, you and your friend have set up a secure method to talk to each other without anyone else being able to listen in. That’s essentially what happens in secure communications like HTTPS!


> [The Illustrated TLS 1.2 Connection](https://tls12.xargs.org/) - Every byte explained and reproduced
> [The Illustrated TLS 1.3 Connection](https://tls13.xargs.org/) - Every byte explained and reproduced








