# Requests

- INVITE
- JOIN
- CONFIRM JOIN
- UOMe
- PENDING
- ACCEPT
- CANCEL
- TOTALS

## INVITE
Users C1 invites user C2
```
{
    "request": "INVITE",
    "user": "C1",
    "invitee": "C2",
    "invite_email": "c2@y.com",
    "inviter_signature": "{C1, C2, c2@y.com}!C1"
}
```

## JOIN
User C2 has a secret code for an invite from C1
```
{
    "request": "JOIN", 
    "user": "C2",
    "secret_code": "1234",
    "invite_signature": "{C2, 1234}!C2"
}
```

## MAINSERVER JOIN
JOIN request sent by the register server after C2 sends him a JOIN request
```
{
    "request": "JOIN", 
    "user": "C2"
}
```

## CONFIRM JOIN
User C2 received a correct response from the Register server after a JOIN request and answer to confirm he wants to join
```
{
    "request": "CONFIRM JOIN",
    "user": "C2",
    "signature": "{C1, C2, c2@y.com}!C2"
}
```

## UOMe
User C1 issues UOMe with C2
```
E:{
    "request": "UOMe",
    "user": "C1",
    "borrower": "C2",
    "amount": "1000",
    "salt": "1234",
    "signature": "{C1, C2, 1000, 1234}!C1"
}
```

## PENDING
User C1 checks his pending UOMe's
```
E:{
    "request": "PENDING",
    "user": "C1",
    "signature": "{C1, 1234}!C1"
}
```

## ACCEPT
User C1 accepts UOMe #1234 with C2
```
E:{
    "request": "ACCEPT",
    "user": "C1",
    "UOMe": "#1234",
    "signature": "{C1, #1234}!C1"
}
```

## CANCEL
User C1 cancels UOMe #1234 with C2
```
E:{
    "request": "CANCEL",
    "user": "C1",
    "UOMe": "#1234",
    "signature": "{C1, #1234}!C1"
}
```

## TOTALS
User C1 accepts UOMe #1234 with C2
```
E:{
    "request": "TOTALS",
    "user": "C1",
    "salt": "1234",
    "signature": "{C1, 1234}!C1"
}
```

# Responses

- ACK
- JOIN
- UOMe
- PENDING
- TOTALS

## ACK
Response sent when there is nothing to respond :-p
Empty HTTP response with 200 code

## JOIN
Response to a JOIN request from user C2 invited by C1
```
{
    "response": "JOIN",
    "main_server_signature": "{C2}!M",
    "inviter_signature": {C1, C2, c2@y.com}!C1,
    "register_server_signature": {C1, C2, c2@y.com}!C1
}
```

## MAINSERVER JOIN
JOIN response from the main server
Response to a JOIN request from user C2 invited by C1
```
{
    "response": "JOIN",
    "main_server_signature": "{C2}!M"
}
```

## UOMe
Response to UOMe request from user C1 with teh UOMe ID #1234
```
E:{
    "response": "UOMe",
    "UOMe": "#1234
}
```

## PENDING
Response to PENDING request from user C1
```
E:{
    "response": "PENDING",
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

## TOTALS
Response to TOTALS request from user C1
```
E:{
    "response": "TOTALS",
    "entries": [
        {
            "other_user": "C2",
            "amount": "1000"
        },
    ]
}
```