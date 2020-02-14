# User
### Rider
A user who requests for a riding.
### Driver
A user who accepts riders' requests and provides them riding.

# QRBucks
A baloney currency used in this app. Users give each other QRBucks by scanning QR codes.

# DriveRequest
## Fare
How much, in QRBucks, that a rider needs to pay a driver for a particular riding.
### SuggestedFare
A fare suggested by the system depending on some conditions.
### OfferedFare
A fare offered by a rider for a particular riding. The offered fare should be more than or equal to the suggested fare.

## Location
### PickupLocation
A location where a rider requests for a pickup.
### Destination
A location where a rider wants to go.

## status
### accepted
Indicate that the request is accepted by a driver.
### ongoing
Indicate that the driver has picked up the rider and is driving to the destination.
### finished
Indicate that this request is finished. (The rider may or may not rate this request.)
### canceled
Indicate that the rider canceled this request.
### declined
[need definition]
### aborted
[need definition]

## Rating
The rider can rate the driver from 1 to 5 stars depending on how satisfied the rider feels for this riding.
The driver can also rate the rider (depending on if the rider was punctual, left clean and tidy etc.)

## 