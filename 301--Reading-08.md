## Computer Network - AAA (Authentication, Authorization and Accounting)

- Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.

> Think of AAA like a bouncer at a nightclub. The bouncer has three main jobs: 1)Authentication: The bouncer checks your ID to make sure you're old enough to enter the club. In the same way, Authentication is the process of verifying who you are before you are granted access to a system or service. 2) Authorization: Once the bouncer has confirmed your age, they will decide whether or not to let you in based on their rules. Similarly, Authorization is the process of determining what you are allowed to do once you have been granted access to a system or service. 3) Accounting: Finally, the bouncer keeps track of how many people are coming in and out of the club throughout the night. Similarly, Accounting is the process of recording and tracking the actions that a user takes within a system or service.

> - So, AAA is essentially a system for ensuring that only authorized users can access a system or service, that they are given the appropriate permissions once they're in, and that their actions within the system are recorded and tracked for security and monitoring purposes.
> - shout out chatgpt for helping me understand better with the storyline.


- What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?

>  If the ACS server fails to authenticate, the administrator should mention using the local database of the device as a backup, in the method list, to implement AAA.


- What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.

>  Network Access Server (NAS) sends authentication requests to the ACS server and the server takes the decision to allow the user to access the network resource or not according to the credentials provided by the user. 




## RADIUS Concepts

- What are the benefits of using RADIUS for authentication and authorization?

> Centralized management, enhanced security, scalability and flexibility


- What is RADIUS and what does it stand for?

> RADIUS (Remote Authentication Dial-In User Service) is a networking protocol used to provide centralized authentication, authorization, and accounting (AAA) management for users who connect and use network resources such as Wi-Fi, VPN, or wired connections.


- Research: What encryption algorithms does RADIUS use?


> - Message Digest 5 (MD5): MD5 is a widely used hash function that creates a fixed-length digest based on the input data. In RADIUS, MD5 is commonly used to hash the shared secret between the RADIUS client and server, which is used to encrypt and decrypt authentication data.

> - Secure Hash Algorithm 1 (SHA-1): SHA-1 is a cryptographic hash function that creates a fixed-length output based on the input data. It is commonly used in RADIUS for hashing the shared secret between the client and server.

> - Advanced Encryption Standard (AES): AES is a symmetric encryption algorithm that can be used to encrypt and decrypt authentication data in RADIUS. AES provides strong security and is widely used in many applications.

> - Triple Data Encryption Standard (3DES): 3DES is a symmetric encryption algorithm that uses three iterations of the DES algorithm to provide strong encryption. It is less commonly used in RADIUS than AES.
