# Requests

- [REGISTER GROUP](#register-group)
- [GROUP INVITE](#group-invite)
- [GET GROUP INFO](#get-group-info)
- [GROUP JOIN](#group-server-join)
- [MAIN SERVER JOIN](#main-server-join)
- [CONFIRM JOIN](#confirm-join)
- [ISSUE UOMe](#issue-uome)
- [CANCEL UOMe](#cancel-uome)
- [PENDING UOMes](#pending-uomes)
- [ACCEPT UOMe](#accept-uome)
- [CHECK TOTALS](#check-totals)
- [GET EMAIL-KEYS MAP](#get-email-key-map)

## REGISTER GROUP
THIS REQUEST PROBABLY WON'T BE IMPLEMENTED FOR THE COURSE, SINCE IT'S NOT STRICTLY NECESSARY.

_**It lets group servers change addresses without notifying the users and also provides the possibility for easy to use web clients in the future (although a web client brings with it the need to trust the main server not to send malicious code to the browser)**_

Group server owner C0 registers the group server and proxy with the Main server.

> **Groupt server -> Main server**
>
> **POST: /register-group**
>```
{
    "group_name": "MyGroup",  
    "owner": "C0",               # The signing public key of the owner
    "group_address": "mygroup.com",
    "proxy_address": "mygroup.com/proxy",
    "owner_signature": "{MyGroup, C0, group_address, proxy_address,}!C0"
}
# Notes: 
```
> **Response: 201 Created**
>
```
{
    "group_uuid": "G1",
    "group_name": "MyGroup",  
    "owner": "C0",
    "group_address": "mygroup.com",
    "proxy_address": "mygroup.com/proxy",
    "main_signature": "{G1, MyGroup, C0, group_address, proxy_address,}!M"}  # proves the main server received the correct group information.
}
# Notes: A way to securely update server addresses should be possible but it's not in the scope of this project
```

### Possible errors
- 400 Bad request: Wrong format
- 401 Unauthorized: Signature verification failed


## GROUP INVITE
Users C1 invites user C2 to G1 (group 1).
 
> **C1 -> Group server**
>
> **POST: /invite-user**
>```
{
    "group_uuid": "G1",  # not necessary but makes group servers that serve multiple groups possible.
    "user": "C1",
    "invitee": "C2",
    "invite_email": "c2@y.com",
    "inviter_signature": "{G1, C1, C2, c2@y.com}!C1"
}
# Notes: 
```
> **Response: 202 Accepted**
>
```
{
    "group_uuid": "G1",
    "user": "C1",
    "invitee": "C2",
    "invite_email": "c2@y.com",
    "group_server_signature": {G1, C1, C2, c2@y.com}!G
}
# Notes: An invitation e-mail with a secret code is sent to c2@y.com
```

### Possible errors
- 400 Bad request: Wrong format or one or more C1 in G1 or C2 in G1 do not exist
- 401 Unauthorized: Signature verification failed
- 403 Forbidden: User isn't in the group, can't invite


## GET GROUP INFO
THIS REQUEST PROBABLY WON'T BE IMPLEMENTED FOR THE COURSE, SINCE IT'S NOT STRICTLY NECESSARY.

_**It lets group servers change addresses without notifying the users and also provides the possibility for easy to use web clients in the future (although a web client brings with it the need to trust the main server not to send malicious code to the browser)**_

C2 goes to the main server to get the relevant information about the group.

> **Group server -> Main server**
>
> **POST: /get-group-info**
>```
{
    "group_name": "MyGroup",  
    "owner": "C0",               # The signing public key of the owner
    "group_address": "mygroup.com",
    "proxy_address": "mygroup.com/proxy",
    "owner_signature": "{MyGroup, C0, group_address, proxy_address,}!C0"
}
# Notes: 
```
> **Response: 201 Created**
>
```
{
    "group_uuid": "G1",
    "group_name": "MyGroup",  
    "owner": "C0",
    "group_address": "mygroup.com",
    "proxy_address": "mygroup.com/proxy",
    "main_signature": "{G1, MyGroup, C0, group_address, proxy_address,}!M"}  # proves the main server received the correct group information.
}
# Notes: A way to securely update server addresses should be possible but it's not in the scope of this project
```

### Possible errors
- 400 Bad request: Wrong format
- 401 Unauthorized: Signature verification failed


## GROUP SERVER JOIN
User C2 has a secret code for an invite to G1 from C1.

> **C2 -> Group server**
>
> **POST: /join-group**
>```
{ 
    "group_uuid": "G1", # not necessary but makes group servers that serve multiple groups possible.
    "user": "C2",
    "decryption_key": "D2", # does the group server need this?
    "secret_code": "1234", 
    "invite_signature": "{G1, C2, D2, 1234}!C2" # is signing the secret code useful?
}
# Notes: 
```
> **Response: 201 Created**
>
```
{
    "group_uuid": "G1",
    "inviter": "C1",
    "inviter_signature": "{G1, C1, C2, c2@y.com}!C1"
    "user": "C2",
    "decryption_key": "D2",
    "invite_email": "c2@y.com",
    "group_server_signature": {G1, C1, inviter_sig, C2, D2, c2@y.com}!G # proves that the user existed on the group server.
}
# Notes: C2 can prove both that C1 invited him and that G accepted him into the group.
```

### Possible errors
- 400 Bad request: Wrong format or one or more C1 in G1 or C2 in G1 do not exist
- 401 Unauthorized: Signature verification failed
- 403 Forbidden: The secret code is incorrect
- 409 Conflict: C2 already exists in G1 

## MAIN SERVER JOIN
JOIN request sent by C2 to the main server (via the proxy server) after the group server accepts it's registration.

> **C2 -> Proxy server -> Main server**
>
> **POST: /join-group**
>```
{ 
    "group_uuid": "G1", 
    "user": "C2",
    "decription_key": "D2",
    "signature": "{G1, C2, D2}!C2" # proves the decrypt key D2 is owned by C2
}
# Notes: 
```
> **Response: 201 Created**
>
```
{
    "group_uuid": "G1",
    "user": "C2"
    "decription_key": "D2",
    "main_server_signature": "{G1, C2, D2}!M"
}
```

### Possible errors
- 400 Bad request: Wrong format or one or more C1 in G1 or C2 in G1 do not exist
- 401 Unauthorized: Signature verification failed
- 409 Conflict: C2 already exists in G1 


## CONFIRM JOIN
User C2 received a correct response from the main server after a JOIN request and wants to confirm he is sucessfuly registerd in both the group server and the main server.

> **C2 -> Group server**
>
> **POST: /confirm-join**
>```
{ 
    "group_uuid": "G1",
    "inviter": "C1",
    "user": "C2",
    "decryption_key": "D2",
    "invite_email": "c2@y.com",
    "inviter_signature": "{G1, C1, C2, c2@y.com}!C1",
    "group_server_signature": "{G1, C1, inviter_sig, C2, D2, c2@y.com}!G",
    "signature": "{group_server_signature}!C2"
}
# Notes: 
```
> **Response: 200 OK**
>
```
{
    "group_uuid": "G1",
    "user": "C2",
    "decryption_key": "D2"
}
# Notes: Not sure if it's worth it for the group server to sign that he accepted the confirmation
```

### Possible errors
- 400 Bad request: Wrong format or one or more C1 in G1 or C2 in G1 do not exist
- 401 Unauthorized: Signature verification failed
- 403 Forbidden: Can't confirm a join for another user
- 409 Conflict: C2 already confirmed


## ISSUE UOMe
User C1 issues UOMe to C2 in group G1.

> **C1 -> Proxy server -> Main server**
>
> **POST: /issue-uome**
>```
E:{
    "group_uuid": "G1",       # because the main server handles multiple different groups
    "user": "C1",             # users are identified by their public signing keys
    "borrower": "C2",
    "value": 1000,           # uome values are **in cents** and **must be positive**
    "description": "reason",   # a textual description of why the UOMe was issued
    "salt": k,
    "signature": "{G1, C1, C2, 1000, reason}!C1" 
}
# Notes: the salt was removed since it serves no purpose in this request.
```
> **Response: 201 Created**
```
E:{
    "uome_uuid": "#1234",
    "group_uuid": "G1",
    "user": "C1",
    "borrower": "C2",
    "value": 1000,
    "description": "reason",
    "salt": k,
    "signature": "{#1234, G1, C1, C2, 1000, reason}!M"
}
# Notes: the UOMe data and signature is sent so C1 can prove that uome_uuid has those values
```

### Possible errors
- 400 Bad request: Wrong format or one or more of G1, C1 in G1 or C2 in G1 do not exist
- 401 Unauthorized: Signature verification failed
- 403 Forbidden: User is not permitted to do this

## CANCEL UOMe
User C1 cancels UOMe #1234 for group G1 with C2.
>```
E:{
    "group_uome": "G1",
    "request": "CANCEL",
    "user": "C1",
    "UOMe": "#1234",
    "signature": "{C1, #1234}!C1"
}
```
> Sent from C1 to the proxy server, which forwards it to the main server.
> [Response](#main-server-generic-ack-response)

## PENDING UOMes
User C2 checks his pending UOMe's for group G1.
>```
E:{
    "group_uuid": "G1",
    "request": "PENDING",
    "user": "C2",
    "signature": "{C2, 1234}!C2"
}
```
> Sent from C2 to the proxy server, which forwards it to the main server.
> [Response](#pending-uomes-response)

## ACCEPT UOMe
User C2 accepts UOMe #1234 issued by C1
> **C2 -> Proxy server -> Main server**
>
> **POST: /accept-uome**
>```
E:{
    "group_uuid": "G1",
    "loaner": "C1,
    "user": "C2",
    "amount": 10,
    "UOMe": "#1234",
    "signature": "{G1, C1, C2, 10, #1234}!C2"
}
```
> **Response: 200 OK**
>
```
Empty HTTP response with 200 code.
```
### Possible errors
- 400 Bad request: Wrong format or one or more of G1, C1 in G1 or C2 do not exist
- 401 Unauthorized: Signature verification failed
- 403 Forbidden: User is not permitted to do this

## CHECK TOTALS
User C1 checks his simplified debts for group G1.
> **C1 -> Proxy server -> Main server**
>
> **POST: /check-totals**
>```
E:{
    "group_uuid": "G1",
    "user": "C1",
    "salt": "1234",
    "signature": "{C1, 1234}!C1"
}
```
> **Response: 200 OK**
>
```
E:{
    "group_uuid": "G1",
    "user": "C1",
    "entries": [
        {
            "other_user": "C2",
            "amount": "1000"
        },
    ]
}
```
### Possible errors
- 400 Bad request: Wrong format or one or more of G1 or C1 in G1 do not exist
- 401 Unauthorized: Signature verification failed
- 403 Forbidden: User is not permitted to do this

## GET EMAIL-KEY MAP 
User C1 asks the group server for the email-key mapping of its own group (G1).
> **C1 -> Group server**
>
> **POST: /email-key-map**
>```
{
    "group_uuid": "G1",
    "user": "C1",
    "salt": "1234",
    "signature": "{C1, 1234}!C1"
}
```
> **Response: 200 OK**
>
```
E:{
    "group_uuid": "G1",
    "user": "C1",
    "entries": [
        {
            "other_user_email": "C2_email",
            "other_user_public_key": "C2_public_key",
        },
    ]
}
```
### Possible errors
- 400 Bad request: Wrong format or one or more of G1 or C1 in G1 do not exist
- 401 Unauthorized: Signature verification failed
- 403 Forbidden: User is not permitted to do this

# Group server responses

- [GENERIC ACK](#group-server-generic-ack-response)
- [GROUP JOIN](#group-join-response)

## GROUP SERVER GENERIC ACK RESPONSE
Response sent when there is nothing to respond :-p
Empty HTTP response with 200 code


## GROUP JOIN RESPONSE
Response to a JOIN request from user C2 invited by C1 for group G1.
```
{
    "response": "JOIN",
    "group_uuid": "G1",
    "main_server_signature": "{C2}!M",
    "inviter_signature": {C1, C2, c2@y.com}!C1,
    "register_server_signature": {C1, C2, c2@y.com}!C1
}
```


# Main server responses

- [GENERIC ACK](#main-server-generic-ack-response)
- [MAIN SERVER JOIN](#main-server-join-response)
- [ISSUE UOMe](#issue-uome-response)
- [CANCEL UOMe](#cancel-uome-response)
- [PENDING UOMes](#pending-uomes-response)
- [ACCEPT UOMe](#accept-uome-response)
- [CHECK TOTALS](#check-totals-response)


## MAIN SERVER GENERIC ACK RESPONSE
Response sent when there is nothing to respond :-p
Empty HTTP response with 200 code

## MAIN SERVER JOIN RESPONSE
JOIN response from the main server
Response to a JOIN request from user C1 to group G1.
```
{
    "response": "JOIN",
    "group_uuid": "G1",
    "main_server_signature": "{C1}!M"
}
```

## ISSUE UOMe RESPONSE
Response to UOMe request from user C1 with the UOMe ID #1234 from group G1.
```
E:{
    "response": "UOMe",
    "group_uuid": "G1",
    "UOMe": "#1234
}
```

## PENDING UOMes RESPONSE
Response to PENDING request from user C1 for group G1.
```
E:{
    "response": "PENDING",
    "group_uuid": "G1",
    "entries": [
        {
            "id": "#1234",
            "loaner": "C2",
            "borrower": "C1",
            "amount": "1000",
            "salt": "1234",
            "loaner_signature": "{C2, C1, 1000, 1234}!C2"
        },
    ]
}
```

## CHECK TOTALS RESPONSE
Response to TOTALS request from user C1 for group G1.
```
E:{
    "response": "TOTALS",
    "group_uuid": "G1",
    "entries": [
        {
            "other_user": "C2",
            "amount": "1000"
        },
    ]
}
```