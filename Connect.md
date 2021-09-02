## Hole Punching
1. The A sends a connect message for B
2. (optional) if unauthorized it responds with Err Unauthorized
3. if B can't connect via the specified type
   1. B responds with Err Unsupported Type and the supported type
   2. A resends the message with a supported type
4. B sends its Port and IP back
5. B tries to connect to A and A tries to connect to B
## SSL
A takes the role of the client, B the role of the server
1. TLS Handshake without any certificates but signed by the server
## Config
1. A sends a Config message containing (Bandwidth, Accepted Message Types, Min Version, Max Version, optionally its UUID and a signature of this message)
2. B responds with (Bandwidth if lower, Possible Message Types, Version)

## Nodes accessible without Hole Punching
The Node uses port 7575.
Connecting nodes will not do Hole Punching
## Nodes on a local network
Nodes advertise themselves via udp broadcasts !Needs to be more Specific
Nodes listen on port 7575.
Any node on the network connects with that node but doesn't send its UUID
if there are multiple nodes on a device only one will listen on port 7575.