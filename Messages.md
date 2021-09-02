# Default
## All
| Byte      | 0      | 1     | 2     | 3-n       |
|-----------|--------|-------|-------|-----------|
| Content   | Length | ID    | Type  | Type Data |
| Data type | UInt8  | UInt8 | UInt8 |           |
## Direct (Type 0)
| Byte      | 0      | 1-n     |
|-----------|--------|---------|
| Content   | Status | Message | 
| Data type | UInt8  | UInt8   |
## Config (Type 1)
| Byte      | 0-n                |
|-----------|--------------------|
| Content   | connection options |
| Data type | JSON               |
## Response (Type 2)
| Byte      | 0-n     |
|-----------|---------|
| Content   | Message | 
| Data type | UInt8   |
## Broadcast (Type 3)
| Byte      | 0     | 1       | 2-3    | 4       | 5-n          |
|-----------|-------|---------|--------|---------|--------------|
| Content   | TTL   | respond | ID     | SubType | SubType Data |
| Data type | UInt8 | boolean | UInt16 | UInt8   |              |
### Referral (Type 3.0) (respond = false)
| Byte      | 0-15 | 16       |
|-----------|------|----------|
| Content   | UUID | Distance |
| Data type | UUID | UInt8    |
## Route (Type 4)
| Byte      | 0     | 1-16     | 2-3    | 4       | 5-n          |
|-----------|-------|----------|--------|---------|--------------|
| Content   | TTL   | Receiver | ID     | SubType | SubType Data |
| Data type | UInt8 | UUID     | UInt16 | UInt8   |              |
### Connect (Type 4.0)
#### Request:
| Byte      | 0       | 1-2    | 3-n |
|-----------|---------|--------|-----|
| Content   | Type    | Port   | IP  |
| Data type | UInt8   | UInt16 | IP  |
#### Response:
| Byte      | 0-1    | 2-n |
|-----------|--------|-----|
| Content   | Port   | IP  |
| Data type | UInt16 | IP  |
### Contact Request (Type 4.1)
**encrypted with preshared key**
#### Request:
| Byte      | 0-15 | 16-n       |
|-----------|------|------------|
| Content   | UUID | Public Key |
| Data type | UUID | Public Key |
#### Response:
| Byte      | 0-n        |
|-----------|------------|
| Content   | Public Key | 
| Data type | Public Key |

# IP
| Byte      | 0       | 1-n  |
|-----------|---------|------|
| Content   | Type    | Data |
| Data type | UInt8   |      |
## IPv4
| Byte      | 0      | 1      | 2      | 3      |
|-----------|--------|--------|--------|--------|
| Content   | Part 1 | Part 2 | Part 3 | Part 4 |
| Data type | UInt8  | UInt8  | UInt8  | UInt8  |
## IPv6
| Byte      | 0-15    |
|-----------|---------|
| Content   | IP      | 
| Data type | IPv6    |
# Officially recognized types of various Mesh-based programs/standards
## Tunnel (Type 5)
| Byte      | 0     | 1-16     | 2-3    | 4-n     |
|-----------|-------|----------|--------|---------|
| Content   | TTL   | Receiver | ID     | Packet  |
| Data type | UInt8 | UUID     | UInt16 |         |