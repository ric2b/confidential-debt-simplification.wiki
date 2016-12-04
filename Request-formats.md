# Requests

- [GROUP INVITE](#group-invite)
- [GROUP JOIN](#group-join)
- [MAIN SERVER JOIN](#main-server-join)
- [CONFIRM JOIN](#confirm-join)
- [ISSUE UOMe](#issue-uome)
- [CANCEL UOMe](#cancel-uome)
- [PENDING UOMes](#pending-uomes)
- [ACCEPT UOMe](#accept-uome)
- [CHECK TOTALS](#check-totals)

## GROUP INVITE
Users C1 invites user C2 to G1 (group 1). 
>```
{
    "request": "INVITE",
    "user": "C1",
    "invitee": "C2",
    "invite_email": "c2@y.com",
    "inviter_signature": "{C1, C2, c2@y.com}!C1"
}
```
> Sent from C1 to the group server.

## GROUP JOIN
User C2 has a secret code for an invite to G1 from C1.
>```
{
    "request": "JOIN", 
    "user": "C2",
    "secret_code": "1234",
    "invite_signature": "{C2, 1234}!C2"
}
```
> Sent from C2 to group server.
> [Response](#group-join-response)


## MAIN SERVER JOIN
JOIN request sent by C2 to the main server (via the proxy server) after the group server accepts it's registration.
>```
{
    "group_uuid": "G1"
    "request": "JOIN", 
    "user": "C2"
}
```
> Sent from C2 to the proxy server, which forwards it to the main server.
> [Response](#main-server-join-response)

## CONFIRM JOIN
User C2 received a correct response from the group server after a JOIN request and answer to confirm he wants to join
>```
{
    "request": "CONFIRM JOIN",
    "user": "C2",
    "signature": "{C1, C2, c2@y.com}!C2"
}
```
> Sent from C2 to the group server.
> [Response](#group-join-response)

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
    "signature": "{G1, C1, C2, value}!C1" 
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
    "signature": "{uome_uuid, G1, C1, C2, value}!M"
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
User C2 accepts UOMe #1234 with C2
>```
E:{
    "request": "ACCEPT",
    "user": "C2",
    "UOMe": "#1234",
    "signature": "{C2, #1234}!C2"
}
```
> Sent from C2 to the proxy server, which forwards it to the main server.
> [Response](#accept-uome-response)

## CHECK TOTALS
User C1 checks his simplified debts for group G1.
>```
E:{
    "group_uuid": "G1",
    "request": "TOTALS",
    "user": "C1",
    "salt": "1234",
    "signature": "{C1, 1234}!C1"
}
```
> Sent from C1 to the proxy server, which forwards it to the main server.
> [Response](#check-totals-response)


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