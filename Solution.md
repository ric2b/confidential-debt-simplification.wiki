# Solution

## Protocol
In order to ensure confidentiality, availability and integrity of the exchanged information and to prevent attacks that could undermine these principles, a security protocol for user registration has been implemented. A detailed description is given below.

### Used cryptographic protocols
* **HTTPS:** all the involved communications use HTTPS to encrypt the traffic. In this way, confidentiality of the exchanged information is ensured and man-in-the-middle attacks are prevented. HTTPS connection negotiations procedures provide also protection against most of the relevant replay attacks.
* **RSA:** cryptosystem used to generate asymmetric key pairs of 2048 bits. Asymmetric keys are used for authenticating messages sent by the involved entities by means of signatures. To protect the integrity of the signatures an hashing algorithm (TODO: SHA2?) is used to hash the signed message. 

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

[![Registration Protocol](https://github.com/ric2b/confidential-debt-simplification/blob/master/media/protocol/CSC_project_protocol_Group_server_Registration.png)](https://github.com/ric2b/confidential-debt-simplification/blob/master/media/protocol/CSC_project_protocol_Group_server_Registration.png?raw=true)
CSC_project_protocol_Group_server_Registration.png

**_(1)_** The user must send to the main server a REGISTER request that includes G1 ID and a signature containing the name of the new group, the IP address of the Proxy Server, the IP address of the Group Server and the new Group Server public key. The Main Server stores in the database the addresses along with the signature as a future proof of the registration request.

**_(2)_** The Main Server replies confirming the correct registration

###UOMEs 

[![UOMes](https://github.com/ric2b/confidential-debt-simplification/blob/master/media/protocol/CSC_project_protocol_UOMe.png)](https://github.com/ric2b/confidential-debt-simplification/blob/master/media/protocol/CSC_project_protocol_UOMe.png?raw=true)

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

####ACCEPT UOME
User C2 confirms the UOME received in PENDING

**_(9)_** C2 signs everything and accept the UOME

**_(10)_** The Main server stores the signature received in C2 as a future proof that the UOME was accepted by C2. The correct operation is acknowledged in _(11)_ 

### MINOR REQUESTS

#### CHECK TOTALS
![]( https://github.com/ric2b/confidential-debt-simplification/blob/master/media/protocol/CSC_project_protocol_Check_Totals.png?raw=true )

C1 wants to check his total debts.

**_(1)_** A request signed by C1 is sent to the Main Server

**_(2)_** The Main Server replies with an array of totals (since totals can include multiple users). This response is encrypted in order to ensure the confidentiality.

#### GET NAME
![]( https://github.com/ric2b/confidential-debt-simplification/blob/master/media/protocol/CSC_project_protocol_Check_Key_map.png?raw=true )

C1 can make a request to ask for email address associated to a certain email to the group server

**_(1)_** the Group Server is asked for C2 email address. C1 signs C2 and G1 and send the request to authenticate himself.

**_(2)_** the Group Server replies with the requested information, including also the signature of C2 aquired during the registration process to prove that email is really the one belonging to C2.

