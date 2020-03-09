# Content
### [User](#user-1)
[Rider](#rider)  [Driver](#driver)  [UserName](#username) [ContactInfo](#contactinfo)
### [QRBucks](#qubucks-1)
### [DriveRequest](#driverequest-1)
[Fare](#fare)  [Location](#location)  [Status](#status)  [Rating](#rating)

# User
## Rider
A user who requests for a riding.
## Driver
A user who accepts riders' requests and provides them riding.
## UserName
The name that displayed publicly. (can be duplicated)
## ContactInfo
Include a user's phone number and email.

# QRBucks
A baloney currency used in this app. A **rider** can generate a QRBuck for his/her **driver** to scan to pay.

# DriveRequest
Riders can post DriveRequests to the public and drivers can accept available DriveRequests.
A DriveRequest contains the requester (the rider), the driver (might be blank), the [pickup location](#pickuplocation), the [destination](#destination), the date and time that the request is created, the [SuggestFare](#suggestfare), the [OfferedFare](#offeredfare) and the [request status](#status).

## Fare
The money a rider needs to pay a driver for a particular riding.
### SuggestedFare
The suggested fare is calculated by the system depending on some conditions.
### OfferedFare
A fare offered by a rider for a particular riding. The offered fare should be more than or equal to the suggested fare.

## Location
### PickupLocation
A location where a rider requests for a pickup.
### Destination
A location where a rider wants to go.

## Status
### Pending
Indicate that the request has been posted and waiting for a driver to accept.
### Accepted
Indicate that the request is accepted by a driver and the driver is waiting for the rider to confirm.
### Confirmed
Indicate that the rider has confirmed the ride and waiting for being picked up.
### Ongoing
Indicate that the driver has picked up the rider and is driving to the destination.
### Completed
Indicate that this request is finished. (The rider may or may not rate this request.)
### Cancelled
Indicate that the rider canceled this request before any driver accepts it. 
### Declined
Indicate that a driver has already accepted this request but the rider wants to decline it. The rider can decline a request before being picked up.
### Aborted
Indicate that the rider has already started his/her riding but want to stop this riding.

## Rating
The **rider** can rate the driver for his/her service (**thumbs up** or **thumbs down**). 