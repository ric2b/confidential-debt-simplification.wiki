## Goals and Requirements

We found a problem that we believe to be very common, and our goal is to provide a solution that is simple to use, private, and secure. Every time the three words: simplicity, privacy, and security; appear in the requirements of a problem, solving that problem is immediately a big challenge. We have taken on that challenge and we believe to have came up with solution that has a very good balance between easy of use and security.

Your information, regardless of whatever it is, is your information and you should have full control of what information you share and with who you share it. We strongly believe that a user should never be forced to trade is privacy for convenience. We designed and engineered Group Bank with this principal in mind, therefore, user privacy and security are a big deal for us.

The three pillars of information security are confidentiality, integrity, and availability. Every security requirement you try to meet ultimately boils down to one of these three pillars, and every threat you try to address ultimately threatens one of them. In our cases each of these pillars can be translated to more specific and directed requirements.

Confidentiality: 
- A debt incurred between two users and all of its information (including the users involved) is only available to those users;
- The Group Bank service may have access to the information
- the service provider should not be able to identify the people involved in the UOMes, in other words, the UOMes should be private
	
Integrity:
- the service provider should not be able to change or forge UOMe records
- the users should not be able to create fake UOMe records

Availability:
- the history of the UOMes should be kept forever
- any user should be able to access its history at any time

## Structure

### Ok, how? I don't want my transactions out in the open
The system relies on a fundamental idea: The identities of the users should be decoupled from the transaction history, such that any one server knows, at most, just one of them. If the server managers don't collude with each other (we'll explain later why this would be unlikely), your transaction data is safe. 

This decoupling is done by assigning random numbers to users, as identifiers. The server storing the transactions and making calculations only sees these random numbers, so it has no idea who it is. If someone leaks a user's identity to the this server (we call it the _main server_) the server will be able to know all your transactions, but your transactions are still hidden from everyone else (unless the _main server_ leaks it's database).

The users in a group should still be able to identify each other, of course. This is done via what we call the _group server_.
This server keeps track of who is associated with each random number, so that when the _main server_ says "settle your debt by paying 5€ to #9619827364912", the application can show you "settle your debt by paying 5€ to Alice"

Here's a diagram of the architecture:
![Project architecture](media/project_architecture.png)

You probably noticed a third server, the _proxy server_. It will most likely run on the same machine as the _group server_, all it has to do is mask the IP address of users that want to talk to the _main server_, by relaying their communication. It can't read/modify anything because the communication is encrypted with HTTPS

As you can see on the diagram, the _main server_ should be managed by a stranger, since group members know everyone's identity. Imagine it as public service, like GitHub. If it's large enough it won't risk it's reputation by colluding with someone only to get a single group's information (it probably won't even care enough about a single group's information anyway)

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