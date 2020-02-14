# Content
### [User](#user-1)
[Rider](#rider)  [Driver](#driver)
### [QRBucks](#qubucks-1)
### [DriveRequest](#driverequest-1)
[Behaviour](#behaviour)  [Fare](#fare)  [Location](#location)  [Status](#status)  [Rating](#rating)
### [Server](#server-1)
### [Database](#database-1) [Server Database](#server-database)  [User Local Database](#user-local-database) [User Remote Database](#user-remote-database)

# User
### Rider
A user who requests for a riding.
### Driver
A user who accepts riders' requests and provides them riding.

# QRBucks
A baloney currency used in this app. A **rider** can generate a QRBuck for his/her **driver** to scan to pay.
(The QR code may be encrypted for security) 

# DriveRequest

## Behaviour
### Post DriveRequests
A rider can post DriveRequests.
### Accept DriveRequests
A driver can accept avaliable DriveRequests.

## Fare
The money a rider needs to pay a driver for a particular riding.
### SuggestedFare
A fare suggested by the system depending on some conditions.
### OfferedFare
A fare offered by a rider for a particular riding. The offered fare should be more than or equal to the suggested fare.

## Location
?Google Map representation?
### PickupLocation
A location where a rider requests for a pickup.
### Destination
A location where a rider wants to go.

## Status
### Waiting
Indicate that the request has been posted by a rider but no driver has accepted it yet.
### Accepted
Indicate that the request is accepted by a driver, the rider is waiting for pickup.
### Ongoing
Indicate that the driver has picked up the rider and is driving to the destination.
### Completed
Indicate that this request is finished. (The rider may or may not rate this request.)
### Canceled
Indicate that the rider canceled this request. The rider can cancel a request being picked up.
### Declined
[need definition]
### Aborted
[need definition]

## Rating
The **rider** can rate the driver for his/her service (**thumbs up** or **thumbs down**). 

# Server
Riders will send their requests to the server and the server will manage these requests.
The server will also respond to legal requests from users.

# Database
?Firebase?
## Server Database
The server database stores live data supplying for the server. (The server database does not store the past data)

## User Local Database
A user local database manages data in users' phones so that they can check their data offline.

## User Remote Database
A user remote database stores all data for a user so that users can synchronize data to the user local database. 
