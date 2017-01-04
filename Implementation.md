# What did we use to implement Group Bank and why?

## Web Technologies
Group Bank is a web application developed using the [Django](https://www.djangoproject.com) Web framework. We chose Django for four reasons: first, easy of development, we were already familiar with the framework and we felt very comfortable using it; second, its extensive and detailed documentation; third, it is _fast_; and fourh, security, Django provides some functions that help developers avoid many common security mistakes, such as SQL injection, cross-site scripting, cross-site request forgery and clickjacking. In part we also chose Django because we wanted to develop with Python and Django is the _de facto_ standard Web framework for Python. Python  is a very articulated language that allows for easy development and quick deployment.

### Note regarding SQL Injection
SQL injection is a type of attack where a malicious user is able to execute arbitrary SQL code on a database. This can result in records being deleted or data leakage. By using Django’s querysets, the resulting SQL will be properly escaped by the underlying database driver providing protection against SQL Injection attacks.

## Security Technologies

Our communication protocol is based on two standard technologies: RSA and TLS. RSA is used to authenticate the users and to sign records such as an Invite or an UOMe. TLS is used to encrypt the communication between each component in the system. Since all communication is made using the HTTP protocol, we may refer to the pair as HTTPS.

### TLS/HTTPS

HTTPS (HTTP + TLS) is the standard protocol used in every web application. And we are no exception. With the use of HTTPS we ensure:
1. communication between the clients and the servers is encrypted
2. server authentication. The client has the certificates of both the main server and the group server. Once it establishes an HTTPS connection with them it is able to guarantee it is talking to the correct server. 
3. protection against replay attacks.

By using HTTPS, confidentiality of the exchanged information is ensured and man-in-the-middle attacks are prevented. 

### RSA

RSA is an asymmetric cryptosystem. It uses two different but mathematically linked keys, one public and one private. The public key can be shared with everyone, whereas the private key must be kept secret. In RSA cryptography, both the public and the private keys can encrypt a message; the opposite key from the one used to encrypt a message is used to decrypt it. This attribute is one reason why RSA has become the most widely used asymmetric algorithm: It provides a method of assuring the confidentiality, integrity, authenticity and non-reputability of electronic communications and data storage. Here we use RSA for two different purposes: authentication and non-repudiation.

We rely on digital signatures to authenticate users and to prevent entities from repudiating some of their activity. For actions like invitations, registrations, and transactions signatures of the entities involved are kept to avoid non-repudiation. Consequently, we should guarantee that signing and verifying is done correctly. Although the algorithm used to sign a message and verify the signature is the same as for encrypting and decrypting, there are very important differences between the two processes. First of all, you sign the hash of the message and not the message itself, opposed to encrypting where you encrypt the actual message. Consequently, to verify have to have the message itself and compute its hash value, then decrypt the signature and compare the hash of the message with the result of the decryption. To summarize:

Signing: 

1. you have the message: _m_
2. you compute the hash of the message: _hash(m)_
3. and sign by encrypting the hash: _signature = encrypt(hash(m))_

Verifying:

1. you need to have the actual message: _m_
2. you compute the hash of the message: _h = hash(m)_
3. you decrypt the signature: _s = decrypt(signature)_
4. and then compare the result with the hash of the message: is _h == s_?

Practical RSA implementations typically embed some form of structured, randomized padding into the value the message _m_ before encrypting/signing it. This padding ensures that _m_ does not fall into the range of insecure plaintexts, and that a given message, once padded, will encrypt to one of a large number of different possible ciphertexts. RSA padding schemes must be carefully designed so as to prevent sophisticated attacks which may be facilitated by a predictable message structure. Once again, the padding scheme used for signing/verifying is different from the one used for encrypting/decrypting. To encrypt/decrypt the current recommended standard is the Optimal Asymmetric Encryption Padding ([OAEP](https://en.wikipedia.org/wiki/Optimal_asymmetric_encryption_padding)) scheme. However, for sign/verify the current recommended standard if the Probabilistic Signature Scheme for RSA ([RSA-PSS](https://en.wikipedia.org/wiki/PKCS_1)). Of course, we follow the standards and use the RSA-PSS scheme.

The security of an RSA key is in the size of the modulus. We used a modulus with 2048 bits, which is currently considered to be the minimum size required to ensure safety against brute-force attacks given the current computer power available.

## Client application

Initially we intended to follow the current trend and develop a web client that would be able to run in any browser and, consequently, in any operating system (that has a browser). However, we quickly came to the conclusion that using a web application would mean that the user would have to trust the server is sending him the correct code. If you think about it, there is not guarantee that the server will send you a version of the code that you expect. He may send some altered version that does a different thing and may send some sensitive information to the server, for instance you private key.

To solve the problem, we did not see any other solution then developing a native client, and that's what we did. Since all of our work is opensource anybody with the expertise can verify that our code is legit and as long as you download the application from a verified source (such as our github page right here) you can be sure that the code your running does not do any unexpected operations under the hood. The client was developed using python for the backend and the [Qt](www.qt.io) Framework with the [PyQt](https://riverbankcomputing.com/software/pyqt/intro) bindings for the frontend.

Besides ensuring that you run a legit version of the application, one of the big advantages of a native client is that immediately protects the user against all attacks related to javascript and browsers in general. Attacks such as Cross site scripting (XSS), Cross site request forgery (CSRF), and Clickjacking that affect millions of web applications (mostly because people are to lazy to protect against them) are not an issue with a native client.
