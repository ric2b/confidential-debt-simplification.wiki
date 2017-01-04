## Structure
- client
- group server
- proxy server
- main server

Why do we separate the main server and group server?
Why do we require a proxy server to communicate with the main server?


## User Authentication

We do not use a standard username and password scheme to authenticate the user, moreover we never establish an authenticated session between the user and the servers. Instead we rely on the authentication capability of [RSA](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) to authenticate the users with both the group and the main servers.

When a user is created it generates a public key and a private key. The public key is used as the user identifier and must be unique for every user. All members of the group may have access to this key, including the group server and the main server. The private key is kept stored locally, encrypted with a secure password. This keys is **NEVER** shared with anyone and never sent through the network!

There is never a session established between the users and any of the servers. Consequently, the users need to identify themselves every time they make a request. They accomplish this by appending their ID to the request they send to the server. When the servers receive the request, since both the group and the main server keep a record of the registered IDs, they can check their databases and to see if the received ID is registered. However, just claiming to be user C1 does not prove that I am user C1. I need to prove I really am user C1. We accomplish this by having the users sign every request they make and send both the request and its signature to the servers. The servers can then check the signature and confirm that the user claiming to be user C1 really is user C1. Actually what the server is checking is if a user claiming to be the user with public key C1 knows the private key corresponding to C1. For this reason the private key should never be shared with anyone!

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