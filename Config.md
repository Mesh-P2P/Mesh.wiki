## Options
 - Max bandwidth (excluding direct)
 - [Distances](#distances) (array)
 - UUIDs
 - Supported Message types (array)
 - Supported Standard versions (array)
## Distances
### Distance change
Getting new distance:
 1. If any contact has a distance equal or lower than your own
    1. Set own distance one higher than lowest of neighbors (if over limit remove)
 2. Else
    1. Send message [type 1.2](../Messages#distance-without-self-type-12) to your contacts (excluding contact whose distance changed/was excluded)
    2. Set own distance one higher than the lowest response (if over limit remove)

When getting asked for your distance excluding contact ([message type 1.2](../Messages#distance-without-self-type-12)):
 1. Get new distance (excluding the contact, that asked)
 2. Respond with that distance (if over limit respond with FF)