## Modular Arithmetic 

Whenever you think about "time," you're actually using modular arithmetic, which handles cycles of integers and remainders much like how a clock works.

<img width="385" alt="image" src="https://github.com/user-attachments/assets/683d7d04-1693-4649-9593-2d222aa13b6e">

For instance, imagine your clock shows 9:00 (whether it's am or pm doesn't matter).

So the question is, What time will it be in 10 hours?

If you add 9 and 10, you get 19, but a clock that only goes from 1 to 12 can’t show “19 o’clock.”

So, what do you do?

You subtract 12 from 19 and confidently say that the clock will show 7:00.

This illustrates the concept of modular arithmetic, often called "clock arithmetic," because 19 mod 12 = 7 mod 12, where 7 is the remainder when 19 is divided by 12. To learn more about the history behind this concept, you can explore resources at the Institute for Advanced Studies.

**How to Perform Modular Arithmetic **
Modular arithmetic involves finding the remainder when a number is divided by another.

**Example #1 What is 16 mod 12?**

Since 16 divided by 12 equals 1 with a remainder of 4, the answer is 4!

**Example #2 What about 15 mod 2?**

In this case, 15 divided by 2 equals 7 with a remainder of 1, so the answer is 1!

**Example #3 And for 18 mod 9?**

18 divided by 9 equals 2 with no remainder, so 18 mod 9 is 0!

Key Takeaway: The essence of modular arithmetic is all about focusing on the remainder! But just as with divisibility, the remainder must always be positive.

**Example #4 Let's evaluate -97 mod 11.**

Here, -97 divided by 11 equals -8 with a remainder of -9.

However, since the remainder is negative, we adjust by increasing the quotient by 1, so -97 divided by 11 equals -9 with a remainder of 2, because 11(-9) + 2 = -97.

Thus, -97 mod 11 equals 2!

**Modular Congruence**

<img width="536" alt="image" src="https://github.com/user-attachments/assets/c9d152ef-45ec-4cde-ac98-cac1af2b5e54">

In number theory, we often examine whether two integers say a and b, leave the same remainder when divided by a number m. This is the idea behind modular congruence.

Congruence, a concept introduced by Carl Friedrich Gauss, is essentially a statement about divisibility. Gauss proposed that if a and b are integers, and m is a positive integer, then a is congruent to b modulo m if and only if m divides the difference between a and b. In simpler terms, congruence modulo m checks whether a and b belong to the same equivalence class.

<img width="536" alt="image" src="https://github.com/user-attachments/assets/60e7b3c6-c5a0-4fb8-90b3-b5cf112bc304">

Let's break it down with an example.

Consider finding the equivalence classes for mod 3. "Mod" refers to the remainder after division, so what are the possible remainders when dividing a number by 3?

The possible remainders are 0, 1, or 2!

Now, these remainders define the equivalence classes for mod 3, which are written as [0], [1], and [2].

But let's go a bit further and identify all the numbers that belong to each class (partition).

Here's a helpful trick: start by listing the equivalence classes as separate columns, then begin at zero and write the numbers consecutively, moving to the next row once you reach the end of the columns, as shown in the image above.

This means that [0] = {…-6,-3,0,3,6,9,…} and [1] = {…-5,-2,1,4,7,10,…} and [2] = {…-5,-1,2,5,8,11,…}

As a summary, Equivalence Classes and Congruence Modulo Every integer in a given equivalence class shares the same remainder when divided by 3!

**Why?**

Because every integer within the equivalence class has the same remainder when divided by 3!

Notice the following:

- 6/3 = 2 with remainder 0.
- 7/3 = 2 remainder 1.
- 8/3 = 2 remainder 2.

So, now let’s see how equivalence classes help us determine congruence.

If n is a positive integer, then integers a and b are congruent modulo n if they have the same remainder when divided by n. Another way to think of congruence modulo is to say that integers a and b are congruent modulo n if their difference is a multiple of n.

**Example1**, 7 and 4 are congruent modulo 3 because not only are they in the same equivalence class, but their difference 7-4 = 3, is a multiple of 3 (i3 divides 3), as shown on the screen.

<img width="536" alt="image" src="https://github.com/user-attachments/assets/2c5c3300-29be-4d7c-a3c0-a2dc4e4ab099">

**Example2**, But 11 and 6 are not congruent modulo 3 because they are not in the same equivalence class, and their difference, 11-6 = 5, is not a multiple of 3, 

<img width="536" alt="image" src="https://github.com/user-attachments/assets/3e8ad620-d1ad-4bc3-b443-ac1030512b7a">

So, what have we learned? If the remainders are equal to each other, then they are congruent! 

**Modular Arithmetic Properties**

<img width="420" alt="image" src="https://github.com/user-attachments/assets/62a88805-0a8d-4c7a-8ce6-e5f926bad927">

First, we have the commutative property. This property tells us that the order in which we add or multiply numbers doesn't matter. In mathematical terms. a plus b equals b plus a,' and 'a times b equals b times a.' This means if you switch the numbers around, the result is still the same.

Next, we have the associative property. This property states that how we group numbers when adding or multiplying doesn't change the result. Mathematically, this is expressed as a plus b, then plus c, is the same as a plus, b plus c,' and similarly, 'a times b, then times c, is the same as a time, b times c.' The key idea here is that the grouping of numbers doesn’t affect the final outcome.

Third, we have the distributive property, which is a bit more complex. It tells us that multiplication distributes over addition. The equation for this is a time, b plus c, is the same as a times b, plus a times c,' and the reverse also holds. This property is crucial in simplifying expressions in modular arithmetic.

Now, let’s talk about the additive identity. This means that adding zero to any number doesn’t change that number. a plus zero equals zero plus a, and it all equals a.' The number zero is special because it doesn’t change the value when added to any other number.

Moving on, we have the multiplicative identity. Here, multiplying any number by one leaves the number unchanged. A times one equals one times a, and it all equals a.' Just like zero in addition, one is a special number in multiplication because it doesn't alter the value. 

* **Symmetric Property:** This property is useful in encryption and decryption processes, where the key operation can be reversed to retrieve the original message.

* **Transitive Property:** In cryptographic algorithms, this property ensures that intermediate values in a series of computations maintain consistency, which is essential for secure data transmission.

* **Scalar Multiple:** This property is crucial in algorithms like RSA, where large numbers are multiplied during encryption and decryption processes.

* **Addition Property:** This property ensures that when multiple components of a message are combined (e.g., during the encryption process), the modular relationship is maintained.

* **Multiplication Property:** This property is key to encryption schemes like RSA, where numbers are multiplied and raised to powers within a modular system.

* **Subtraction Property:** This property helps in algorithms that involve subtracting values during the encryption or decryption processes, ensuring that the modular relationship is preserved.

**Application in Encryption Algorithms**

These properties of modular arithmetic are the backbone of several encryption algorithms, such as:

- **RSA Algorithm:** RSA relies heavily on modular arithmetic, particularly in its use of modular exponentiation and multiplication to encrypt and decrypt messages. The properties ensure that operations within the modular system remain consistent, which is crucial for security.
- **Elliptic Curve Cryptography (ECC):** ECC uses modular arithmetic in the context of elliptic curves over finite fields. The properties ensure that the points on the curve maintain their relationships after arithmetic operations, enabling secure encryption and decryption.
- **Advanced Encryption Standard (AES):** While AES primarily uses operations in finite fields, modular arithmetic underpins many of its principles, particularly in the key schedule and round transformations.

**Example:** 

<img width="334" alt="image" src="https://github.com/user-attachments/assets/ef18a4dd-50e9-42d2-95c8-be86b2c287a4">


<img width="760" alt="image" src="https://github.com/user-attachments/assets/f925c4f1-7a30-4caa-9dec-a67f06f19396">

**Euler's Totient Function**


<img width="618" alt="image" src="https://github.com/user-attachments/assets/e3a0dbf1-a26b-4976-ac58-9b155b0309d4">
<img width="618" alt="image" src="https://github.com/user-attachments/assets/091d950c-7ed3-4e44-a305-ef21fb934a4f">

## **RSA Algorithm** 

<img width="618" alt="image" src="https://github.com/user-attachments/assets/5621b6e5-9de7-4c14-9681-000b94c51a3b">

Example:

<img width="800" alt="image" src="https://github.com/user-attachments/assets/f70eaa71-56e7-4771-85b8-32fa0bacacb2">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/d2ca293b-6cd4-4fa0-925b-9a6e16502b31">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/8989feac-2e43-4f52-95b6-774e266e9d88">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/c195aeac-a35a-46db-b54f-22b70ae10440">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/a5609e91-524d-4e1e-89cf-c90a1be5f71f">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/53947653-9df5-41cd-a922-5376391ccedb">
<img width="800" alt="image" src="https://github.com/user-attachments/assets/3720c651-c436-4d6a-9038-a357217af104">


## **AES Algorithm**

![image](https://github.com/user-attachments/assets/b995b355-b788-4350-8bd1-15b614fe2ed5)

**AES Encryption and Decryption Process**

AES (Advanced Encryption Standard) is a widely used encryption algorithm designed to secure data by transforming plaintext into ciphertext. This transformation occurs through a series of operations, carried out in multiple rounds, each consisting of several steps aimed at obscuring the original message and making it difficult to reverse the process without the correct key.

**AES Encryption Process**
* Step 1: Initial Round - Add Round Key
<img width="700" alt="image" src="https://github.com/user-attachments/assets/24020b38-52e2-4887-a253-9c44c69a48b6">

The encryption process begins with the plaintext, which is the data you want to encrypt. The first operation in AES is called "Add Round Key." This step involves combining the plaintext with the first part of the key using an XOR operation. This step introduces key-specific information right from the start, making the encryption unique.

* Step 2: Rounds 1 to 9 - Core Encryption Steps
<img width="861" alt="image" src="https://github.com/user-attachments/assets/d05a9618-ddde-4c5a-a772-0c52cb8a3ce7">

AES then proceeds through multiple rounds (typically 9 in this example), where each round involves four main steps that transform the plaintext into a more complex form:

**Substitute Bytes:** Each byte of the data is replaced with another byte using a predefined substitution box (S-box). This non-linear substitution scrambles the data, enhancing security.

**Shift Rows:** The rows of the state matrix (a 4x4 grid of bytes) are shifted to the left by varying amounts:
* * Row 0: No shift
* * Row 1: Shift left by 1 position
* * Row 2: Shift left by 2 positions
* * Row 3: Shift left by 3 positions
* * This step helps spread out the data, increasing diffusion.

**Mix Columns:** Each column of the state matrix is mixed by applying a polynomial transformation that combines the bytes within the column, further scrambling the data.

**Add Round Key:** The data is combined with another portion of the encryption key using the XOR operation, similar to the initial round, adding more key-specific information.
These four steps are repeated across each of the first 9 rounds, with each round further transforming and securing the data.

* Step 3: Final Round (Round 10)
<img width="320" alt="image" src="https://github.com/user-attachments/assets/14d91101-3fba-4a18-927c-f8fd5eab84bd">


The final round is similar to the previous rounds but omits the "Mix Columns" step. This ensures that the encryption process can be reversed during decryption. The steps involved are:

**Substitute Bytes: (As before)**
**Shift Rows: (As before)**
**Add Round Key: (As before)**

After completing this round, the data is fully encrypted, and the output is called the ciphertext.

**AES Decryption Process**
![image](https://github.com/user-attachments/assets/3c0e344c-8989-46c3-a0bd-290bfdc61972)

Decryption in AES is essentially the reverse of the encryption process. It transforms the ciphertext back into the original plaintext using the same key.

* Step 1: Initial Round (Reverse of Round 10)

Decryption begins by reversing the operations of the final encryption round:

**Add Round Key:** (Reverse of the last round's 'Add Round Key')
**Inverse Shift Rows:** The rows of the data matrix are shifted to the right, undoing the "Shift Rows" operation.
**Inverse Substitute Bytes:** The bytes are substituted back to their original values using the inverse of the S-box.

* Step 2: Rounds 9 to 1 - Reverse the Core Steps

The decryption process continues by reversing the operations of the previous rounds:

**Add Round Key:** (As before)
**Inverse Mix Columns:** The columns are mixed back to their original form using an inverse mix operation.
**Inverse Shift Rows:** (As before)
**Inverse Substitute Bytes:** (As before)

These steps are repeated for each of the 9 rounds, gradually transforming the ciphertext back into the original plaintext.

* Step 3: Final Decryption Round (Reverse of Initial Encryption Round)

The final round of decryption involves the same steps as the first encryption round, but in reverse order. After this round, the original plaintext is fully recovered from the ciphertext.

**Additional Explanations:**

**State Matrix:** The input data in AES is organized into a 4x4 state matrix, where each element represents a byte of data.
**Mix Columns:** This step transforms each column in the state matrix by applying matrix multiplication in the Galois field, introducing diffusion and nonlinearity for enhanced encryption security.
**Key Addition (AddRoundKey):** This fundamental step involves combining the state matrix with a round key to introduce key-specific information and strengthen cryptographic security.

Decryption in AES involves reversing the encryption process by applying the inverse of each step, including AddRoundKey, InvShiftRows, InvSubBytes, and InvmixColumns, using the round keys in reverse order. This ensures that the original data can be securely retrieved only by those who possess the correct decryption key.

## Elliptic Curve Cryptography (ECC) Algorithm

After the introduction of RSA and Diffie-Hellman, researchers began exploring additional cryptographic solutions rooted in mathematics, searching for algorithms beyond factoring that could function effectively as Trapdoor Functions. In 1985, new cryptographic algorithms were proposed based on an advanced area of mathematics known as elliptic curves.

But what exactly is an elliptic curve, and how does its underlying Trapdoor Function work? Unlike factoring, which most of us encountered in middle school, the mathematics of elliptic curves is less familiar and more complex. While the math and concepts might be challenging to grasp, I'll do my best to explain them in the following sections. (If it starts to get overwhelming, feel free to skip ahead to the section titled "What does it all mean.")

An elliptic curve is a set of points that satisfy a particular mathematical equation. The equation for an elliptic curve typically looks like this:

<img width="277" alt="image" src="https://github.com/user-attachments/assets/a2b269bb-0a5d-4402-ae83-f2d9a17faf78">

This equation creates a graph that resembles the Lululemon logo turned on its side.

<img width="412" alt="image" src="https://github.com/user-attachments/assets/7b49cbaa-c862-44e2-953b-b1f0026ced94">

Elliptic curves can be represented in various forms, but technically, an elliptic curve is defined as the set of points that satisfy an equation involving two variables, where one variable is of degree two and the other of degree three. An elliptic curve isn’t just a visually appealing shape; it also possesses certain properties that make it well-suited for cryptography.

**Unique Symmetry**

Take a closer look at the elliptic curve plotted above—it has some intriguing characteristics.

One of these is horizontal symmetry: any point on the curve can be reflected across the x-axis and still remain on the curve. An even more fascinating property is that any non-vertical line will intersect the curve at no more than three points.

Imagine this curve as the setting for a quirky game of billiards. If you pick any two points on the curve and draw a line through them, the line will intersect the curve at exactly one additional point. In this imaginary game of billiards, you would shoot a ball from point A towards point B. When the ball hits the curve, it bounces either straight up (if it’s below the x-axis) or straight down (if it’s above the x-axis) to the opposite side of the curve.

![image](https://github.com/user-attachments/assets/db69a491-01d0-42cb-a133-98c4a84c8c51)

We can think of this billiards move involving two points as a "dot" operation. By "dotting" any two points on a curve, you generate a new point.


<img width="647" alt="image" src="https://github.com/user-attachments/assets/1b9f57fa-a031-4f44-97fa-8106a48fd39b">


It turns out that if you start with an initial point and repeatedly "dot" it with itself n times to reach a final point, figuring out 
n when you only know the final and initial points is extremely difficult. To continue with our quirky billiards metaphor, imagine one person playing this game alone in a room for a random amount of time. It’s easy for them to keep hitting the ball according to the rules. However, if someone else enters the room later and sees where the ball ended up, even if they know all the game rules and the starting position of the ball, they can’t determine how many times the ball was struck without replaying the entire game until the ball lands at the same spot. Easy to perform but hard to reverse—this is the foundation of a very effective Trapdoor Function.

Let’s Get Technical

The simplified curve we've discussed is helpful for illustrating the basic concept of elliptic curves, but it doesn’t accurately represent the curves used in cryptography.

For cryptographic purposes, we need to limit ourselves to numbers within a fixed range, similar to what’s done in RSA. Instead of allowing any value for the points on the curve, we restrict ourselves to whole numbers within a specific range. When computing the elliptic curve formula 

<img width="160" alt="image" src="https://github.com/user-attachments/assets/c6ad55fc-0247-4688-9f59-d2e98c575b62">

We use a method where numbers "roll over" when they reach a maximum value. If we choose a prime number as the maximum, the elliptic curve is known as a prime curve, which possesses excellent cryptographic properties.

Here's an example of a curve

<img width="147" alt="image" src="https://github.com/user-attachments/assets/1dc6681d-ccf0-41ca-84c8-b15b99252e97">

plotted for all numbers within this range.

<img width="564" alt="image" src="https://github.com/user-attachments/assets/9c35c4dc-ab17-45be-aca4-0fbea7254e61">

The elliptic curve discrete logarithm is the challenging problem at the core of elliptic curve cryptography. Despite nearly three decades of research, mathematicians have yet to discover an algorithm that can solve this problem more efficiently than the basic, brute-force method. In other words, unlike the factoring problem, current mathematical understanding hasn't revealed any shortcuts that could weaken the security of a Trapdoor Function based on this problem. This means that, for numbers of the same size, solving elliptic curve discrete logarithms is much more difficult than factoring. Because a more computationally intensive problem leads to a stronger cryptographic system, elliptic curve cryptosystems are considered more secure and harder to break than RSA and Diffie-Hellman.



