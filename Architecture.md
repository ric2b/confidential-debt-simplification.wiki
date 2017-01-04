## Goals and Principals

We found a problem that we believe to be very common, and our goal is to provide a solution that is simple to use, private, and secure. Every time the three words: simplicity, privacy, and security; appear in the requirements of a problem, solving that problem is immediately a big challenge. We have taken on that challenge and we believe to have came up with solution that has a very good balance between easy of use and security.

Your information, regardless of whatever it is, is your information and you should have full control of what information you share and with who you share it. We strongly believe that a user should never be forced to trade is privacy for convenience. We designed and engineered Group Bank with this principal in mind, therefore, user privacy and security are a big deal for us.

## Keeping Information Private

Keeping the information of the users private is one of the main goals of Group Bank. We don't want to have the ability to access the information of the user at any time. However for Group Bank to be able to minimize the number of transactions required to settle the debts within a group it needs to access some of information about the transactions: the amount and the identification of the parties involved. You are probably thinking right now: "but that is almost all of the most relevant and private information regarding a transaction". That is true. We could solve this problem by protecting the users and not providing any identifiable information such as IP addresses or email addresses. However, for the service to work correctly we need to be able to identify who owes money to who and force that person to pay his that. So this solution is no good.

To solve the issue we designed the system based on the fundamental ideas of segregation of duties and knowledge segregation. The idea is to split the responsibility (and ability) to identify the users and the responsibility (and ability) to store and access the transactions. One entity is responsible to identify the user and therefore has knows some identifiable information about the user, and other separate and not related entity is responsible to store and manage the transactions but it only knows the users by their ID (see section [User Authentication](#user-authentication)) which can not use to trace back to the actual user by itself.

The system is comprised with three components: the group server, the main server, and the proxy server. The group server is the one responsible for the identification of the users, but without any knowledge of the transaction history. The main server is core of the Group Bank service, it is the one storing the transaction history and the one who performs the computations necessary to minimize the number of transactions required to settle a debt within a group. However, this last server does not know any identifiable information about the user just a random number that identifies the user within the system but with which the main server is not able to identify the people behind the transactions. As things are right now, there is still a way for the main server to identify a user, and that is through its IP address. This issue can be solved in multiple ways: the cooler way would be for the user to communicate with the server through the [TOR](www.torproject.org) network, which provides complete anonymity to the user. The other would be using a proxy server that is not related in any way to the main server manager and which does not relay the IP address of the user. With the use of a proxy server the main server would see only the IP address of the proxy server a never the user's. 

The use of a proxy server does not imply that the user establishes an HTTPS connection with the proxy server, which in turn establishes another HTTPS connection with the main server and just forwards the messages. No, this is no good, since the proxy server would have access to the information in the transactions. Instead we establish an HTTPS connection with the main server with the proxy server working as a man in the middle. Of course, we know that HTTPS protects all information against man in the middle attacks an, therefore, the proxy server would not have access to any of the information in the transactions. The only information the proxy server knows is that a user with some IP address made a request to the main server.

This strategy works very well if the server managers don't collude with each other. The main server should be managed by a stranger, since group members know everyone's identity. Imagine it as public service, like GitHub. If it's large enough it won't risk its reputation by colluding with someone only to get a single group's information. We argue that it won't even care enough about a single group's information anyway

## User Authentication

We do not use a standard username and password scheme to authenticate the user, moreover we never establish an authenticated session between the user and the servers. Instead we rely on the authentication capability of [RSA](https://en.wikipedia.org/wiki/RSA_(cryptosystem)) to authenticate the users with both the group and the main servers. Please refer to [RSA Usage](Implementation#rsa) to check how we actually use RSA to sign and verify.

When a user is created it generates a public key and a private key. The public key is used as the user identifier and must be unique for every user. All members of the group may have access to this key, including the group server and the main server. The private key is kept stored locally, encrypted with a secure password. This keys is **NEVER** shared with anyone and never sent through the network!

There is never a session established between the users and any of the servers. Consequently, the users need to identify themselves every time they make a request. They accomplish this by appending their ID to the request they send to the server. When the servers receive the request, since both the group and the main server keep a record of the registered IDs, they can check their databases and to see if the received ID is registered. However, just claiming to be user C1 does not prove that I am user C1. I need to prove I really am user C1. We accomplish this by having the users sign every request they make and send both the request and its signature to the servers. The servers can then check the signature and confirm that the user claiming to be user C1 really is user C1. Actually what the server is checking is if a user claiming to be the user with public key C1 knows the private key corresponding to C1. For this reason the private key should never be shared with anyone!

## Non-Repudiation

An important question to have is "Can a user claim the server forged something in his name?" A user that owed money might feel inclined to claim that a transaction was forged and that he doesn't owe it. Sure, since it's probably a group of friends this is unlikely, but the system should still prevent such claims. So what prevents a user from doing it?

Signatures! We take advantage of the power of RSA to prevent repuditory behavior. The way it works is: since only the user has access to its private key, he is the only one able to digitally sign any message with that key, therefore, any message signed with his private key (signature) could only have been signed by that user. With this in mind, we force all transactions to be signed by each user involved. Thus, preventing a user from claiming, later on, that he/she did not accept the transaction.

The servers themselves also have RSA keys, so that the servers also cannot repudiate certain messages (like proving a user was accepted into the group, in case the group server owner decides to delete the user from it's records because he owes him a lot of money).

In short, every entity involved in the system will hold RSA keys and signatures are used in pretty much every action.

## Protocol
In order to ensure confidentiality, availability and integrity of the exchanged information and to prevent attacks that could undermine these principles, a security protocol for user registration has been implemented. A detailed description is given below.

### Registration of user with the Group Server 

[![Registration Protocol](https://github.com/ric2b/confidential-debt-simplification/blob/master/media/protocol/CSC_project_protocol_Invite.png)](https://github.com/ric2b/confidential-debt-simplification/blob/master/media/protocol/CSC_project_protocol_Invite.png?raw=true)


Involved entities:
* **Group Server** 
* **Main Server**
* **User 1 (U1):** the inviter. This user is already registered in the Group Server as part of group G1 and therefore he can invite other users to join the same group. He is identified by his **public key C1**. 
* **User 2 (U2):** the invitee. This user is not registered and he wants to join group G1. This user is identified by his **public key C2**. 

For simplicity some assumptions are made:
* U1 knows the public key of U2 and U2 knows the public key of U1
* U1 knows the email address of U2
* Both users know Main Server public key
* Group server just have one group (G1)

The registration process, as shown in the above diagram, is divided in three main steps:

> Numbers in italic bold between parenthesis are references to the steps in the diagram

#### INVITE
**_(2)_** U1 sends a registration request for user U2 to the group server. U1 includes in his request his own identifier (C1), U2 identifier (C2) and U2 email address, along with a signature of all the previous mentioned parameters. The signature is verified by the Group Server by decrypting the signature with C1 and comparing the hash in the signature with the hash of the plain text parameters, thus ensuring both the integrity of the message and U1 identity.
 
**_(3)_** The inviter signature is stored in the group server database, in order to keep an irrefutable proof that U1 effectively invited U2 and therefore that he must be responsible for the behaviour of that user. This technique is used multiple times in our project in order to guarantee non-repudiation of some performed actions.

**_(4)_** The group server sends an email to U2 containing all the necessary information to complete the registration:
* URL of the proxy server: necessary to communicate with the main server through the proxy server;
* Group Server public key (GS): necessary to verify Group Server signatures;
* A secret code. This shared secret between U2 and the group server is necessary to verify the correctness of U2 email address.

**_(5)_** The Group Server replies to the inviter with a signature of the received paramaters. U1 can then be sure that the server (FINISH)

After the reception of the email the user can effectively proceed with the registration with the Group Server.

#### JOIN
**_(6)_** U2 sends a join request to the group server containing C2 and the secret code previously received by mail, along with a signature of these parameters. 

**_(7)_** The group server verifies the validity of the signature using C2 (obtained in the INVITE request) and, if the secret code is correct, the server replies with a signature containing the inviter signature (stored in the database after INVITE request). In this way U2 can both prove that he was invited by U1 and, in case of successful registration, that the group server accepted the join.

#### CONFIRM JOIN 
**_(8)_** U2 confirms his definitive willingness to join the group by sending to the Group Server the signature of the Group Server signature previously received with the JOIN response. 

**_(12)_** The group server stores the received signature, so that U2 can not repudiate his join. 

**_(9-10)_** Before confirming U2, the Group Server needs to inform the Main Server of the correct registration of U2. This is done through a JOIN message sent to the main server, containing C2 and GS signed by the group server. The main server stores this last signature for non-repudiation and confirms the join. 

**_(11)_** The Group Server then definitively confirms the user and communicates to U2 that he is successfully registered. From now on, U2 will be part of G1 and other invitations can be issued by him.

### Group server registration
A user (group server manager) wants to register a new Group Server and a new Proxy server with the main server.

**_(1)_** The user must send to the main server a REGISTER request that includes G1 ID and a signature containing the name of the new group, the IP address of the Proxy Server, the IP address of the Group Server and the new Group Server public key. The Main Server stores in the database the addresses along with the signature as a future proof of the registration request.

**_(2)_** The Main Server replies confirming the correct registration

###UOMEs 

[![Registration Protocol](https://github.com/ric2b/confidential-debt-simplification/blob/master/media/protocol/CSC_project_protocol_UOMe.png)
CSC_project_protocol_UOMe.png

The above diagram shows different requests related to UOMEs. The proxy server is not showed, but each request must pass through the proxy server first.

####ISSUE UOME

**_(1)_** U1 sends to the Main Server a request for a UOME containing the group id G1, the loaner id C1, the debtor id C2, the actual debt amount X and a brief description of the UOME. 

**_(2)_** The main server stores these values in the database, but the UOME is not still confirmed.

**_(3)_** The main server replies with the UOME_id and a signature that confirms the correct reception of the request by the main server

####CONFIRM UOME

**_(4)_** To confirm the UOME, C1 signs all the paramenters sent in _(1)_ but adding also the UOME ID. In this way we prevent the Main Server from creating multiple UOMEs with the same signature since now every signature contains the unique ID.

**_(5)_** the signature sent in _(4)_ is stored in the Main Server database to prove that the user effectively issued the UOME. The UOME is then correctly confirmed and an acknowledgment is sent back to the user as shown in _(6)_

####PENDING
User C2 can ask for pending UOMEs by issuing a PENDING request.

**_(7)_** U2 asks for his pending UOMEs. To prove that the request comes from U2 a signature is included.

**_(8)_** The Main Server replies with C2 total balance and all the relevant parameters of the UOME issued by C1. C1 signature is also sent so that C2 can check that the UOME he is receiving was effectively issued by a valid user C1

###ACCEPT UOME
User C2 confirms the UOME received in PENDING

**_(9)_** C2 signs everything (again, )

####
