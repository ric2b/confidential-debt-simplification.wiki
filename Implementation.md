# What did we use to implement Group Bank and why?

## Web Technologies
Group Bank is a web application developed using the [Django](https://www.djangoproject.com) Web framework. We chose Django for four reasons: first, easy of development, we were already familiar with the framework and we felt very comfortable using it; second, its extensive and detailed documentation; third, it is _fast_; and fourh, security, Django provides some functions that help developers avoid many common security mistakes, such as SQL injection, cross-site scripting, cross-site request forgery and clickjacking. In part we also chose Django because we wanted to develop with Python and Django is the _de facto_ standard Web framework for Python. Python  is a very articulated language that allows for easy development and quick deployment.

## Security technologies

### Used cryptographic protocols
* **HTTPS:** all the involved communications use HTTPS to encrypt the traffic. In this way, confidentiality of the exchanged information is ensured and man-in-the-middle attacks are prevented. HTTPS provides also protection against replay attacks (TODO: all kind of replay attacks? Should I describe the mechanisms used? Can't find any information) 
* **RSA:** algorithm used to generate asymmetric key pairs of 2048 bits. Asymmetric keys are used for authenticating messages sent by the involved entities by means of signatures. To protect the integrity of the signatures an hashing algorithm (TODO: SHA2?) is used to hash the signed message. 

As mention in the [Protocol](https://github.com/ric2b/confidential-debt-simplification/wiki/Protocol) the communication between the client an both the group and main servers is always secured using HTTPS.  section 

+ Django
+ Python
  - memory safe
- RSA
  - cryptographic library
  - how do we sign
  - 
- Desktop application
  - native application
  - removes all security issues relative to javascript and a browser
- HTTPS