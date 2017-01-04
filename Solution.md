# Solution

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
U1 sends a request of registration for user U2 to the group server. U1 includes in his request his own identifier (C1), U2 identifier (C2) and U2 email address along with a signed 
 



- MITM attacks
- Replay attacks:
	- by some wierdo
	- by the main or group servers
- DoS attacks




