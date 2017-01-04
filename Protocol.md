## Structure
- client
- group server
- proxy server
- main server

Why do we separate the main server and group server?
Why do we require a proxy server to communicate with the main server?

## Protocol

Use some of the diagrams in Lucidchart. It is possible that we need to update some of them

- HTTPS is used for all communications
   What does it protects against?
   What does it not protect?

- Authentication: users are authenticated using RSA keys (signatures)
   Why did we use this authentication mechanism and not a simple login as any other website
   Advantages and disadvantages (disadvantage verifying and signing is more expensive then checking if a password is correct)
   
- Registration
   Description of the process and each step
   Explain the necessity of each step, each signature
   What do we protect with each signature
   How do we protect against the group server creating fake users and using them