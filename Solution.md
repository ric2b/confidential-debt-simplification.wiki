# Solution

# What are we trying to do?

We found a problem that we believe to be very common, and our goal is to provide a solution that is simple to use, private, and secure. Every time all three words: simplicity, privacy, and security; appear in the requirements of a problem, solving that problem is immidiately a big challenge. We have taken on that challenge and we believe to have come up with solution that has a ver good balance between easy of use and security.

Your information, regardless of whatever it is, is your information and you should have full control of what information are you share and with who you share it. We strongly believe that a user should never be forced to trade is privacy for convinience. We designed and engineered GroupBank with this principable in mind. GroupBank simplifies the process of managing debts and loans within groups of friends, while guaranteeing that the three pillars of information security: confidentiality, integrity, and availability are respected.

## How should you (the user) use it?

It is saturday night, you, John and Anna, are studying (playing video games) at your house. Dinner time is approaching and all of you start to get a little hungry and decide to order a pizza. Once the pizza arrives you go get the door and the delivery man says: it will be 24€ please. To be a good host you decide to pay the bill yourself, but since your nobody's mom, the 24€ will be split between you and your friends. You think "No problem, i'll just divide 24€ by 3. How much is that again? Oh 8€ each". You rush to tell your friends that each one owes you 8€ for the pizza. But then, Anna says "But you still owe me 9€ for the concert tickets last week", next John says "Yes Anna, but you still owe me 7€ from last night". At this point nobody knows what is the score... who is winning here? But then, you remember that's what GroupBank is for. You open up the app and issue an You Owe Me (UOMe) with the amount of 24€ to be split between you, Anna, and John. To help you recognize later where did this debt came from, you include a small description "Pizza on study (play) night". Both John and Anna receive a notification (of course they all also use GroupBank, they're not loosers) and confirm it. John and Anna follow your lead and do exactly the same thing for their respective loans. Done! At this point, all three of you know that, it turns out nobody owes anybody anything and you can start eating the pizza while it is still worm.

## Requirements

Information security 

As with any other service that want to provide information security to its use

__**These are just notes for now**__

three pillars of information security: confidentiality, integrity, and availability

Confidentiality is about preventing someone from reading information they're not authorized to read.

Every requirement you try to meet ultimately boils down to one of these three pillars, and every threat you try to address ultimately threatens one of them

- confidentiality: 
	- only the users involved in a UOMe should be able to access the information of such UOMe
	- the service provider should not be able to identify the people involved in the UOMes, in other words, the UOMes should be private
	
- integrity:
	- the service provider should not be able to change or forge UOMe records
	- the users should not be able to create fake UOMe records
	- 

- availability:
	- the history of the UOMes should be kept forever
	- any user should be able to access its history at any time

## Structure



## Protocol
In order to ensure confidentiality, availability and integrity of the exhanged information and to prevent attacks that could undermine these principles, a security protocol has been implemented.

### Used cryptographic protocols
* **HTTPS:** all the involved communications use HTTPS to encrypt the traffic. In this way we ensure the confidentiality of the exchanged information, preventing man-in-the-middle attacks. HTTPS provides also protection against replay attacks.
* **RSA:** algorithm used to generate asymmetric key pairs

### Registration 
![Registration Protocol](https://s29.postimg.org/anhqmtcuv/CSC_project_protocol_Invite.png)


Involved entities:
* Group Server (GS)
* Main Server (MS)
* User 1 (U1): this user is already registered in the GS and he is part of a certain group G1 and therefore he can invite other users to join the same group. He is identified by his public key C1. U1 will be the inviter.
* User 2 (U2): this user is not registered and he wants to join group G1. Therefore, U2 will be the invitee. This user is identified by his public key C2. 

For simplicity some assumptions are made:
* U1 knows the public key of U2 and U2 knows the public key of U1
* U1 knows the email address of U2
* Both users know MS public key

The registration process, as shown in the above diagram, is divided in three main steps:

#### INVITE
U1 sends a request of registration for user U2 to the group server. U1 includes in his request his own identifier (C1), U2 identifier (C2) and U2 email address, along with a signature of all the previous mentioned parameters. The signature is then stored in the group server database. In this way we have an irrefutable proof that U1 effectively invited U2 and therefore must be responsible for the behaviour of that user. This technique is used multiple times in our project in order to guarantee non-repudiation of some performed actions.

The group server sends an email to U2 containing all the necessary information to complete the registration:
* The URL of the proxy server, necessary to communicate with the main server through the proxy server;
* The group server public key GS, necessary to authenticate group server signatures;
* A secret code. This shared secret between U2 and the group server is necessary to verify the correctness of U2 email address

After the reception of the email the user can effectively proceed with the registration in the main server.

#### JOIN
U2 sends a join request to the group server containing his public identity and the secret code previously received by mail, along with a signature of these parameters. The group server verifies the validity of the signature using the stored U2 public key and, if the secret code is correct, the server responds with a signature containing the inviter signature (previously stored in the database). In this way U2 can both prove that he was invited by U1 and that the group server accepted his registration.

#### CONFIRM JOIN 
U2 confirms the join by sending to the group server the signature of the group server signature received with the JOIN response. The group server stores this value in order so that U2 cannot disprove his joining acceptance. Before confirming U2, the group server needs to inform the main server of the correct registration of U2. This is done through a JOIN message sent to the main server containing C2 and GS signed by the group server. The main server stores this last signature for non-repudiation and confirms the join. The group server confirms the user and send communicate to U2 his effective registration.


 



- MITM attacks
- Replay attacks:
	- by some wierdo
	- by the main or group servers
- DoS attacks




