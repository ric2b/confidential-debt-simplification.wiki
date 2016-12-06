The requests API provides a nice and simple interface to create requests and responses.
The 3 base classes are "Request", "Response", and "Connection". The exact implementation of this classes is not very important. They are meant to abstract the communication details.

# Creating a connection and making a request
```
from utils.requests.connection import connect

# we create a connection by calling the connect method and providing the URL
# of the server that we want to connect to
with connect(self.register_server_url) as connection:

  # here we create an invite request
  # note that we do not use the Invite Request initializer
  # instead we used the factory method 'signed()'
  # this allows us to abstract what parameters of the request are signed and what 
  # keys are used for signing - this might be very useful if we later want to change the signatures 
  request = InviteRequest.signed(
     inviter=self,
     invitee_id=invitee_id.encode(),
     invitee_email=invitee_email,
  )

  # once we have a signed request object we can make the request using the "request()" method
  connection.request(request)

```