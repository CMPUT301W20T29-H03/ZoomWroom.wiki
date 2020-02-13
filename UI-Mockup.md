# UI Mockup


## Driver

Driver Login Activity: ![](ui-mockup/Login.png) 

Displays app logo with "DRIVER" specified. Lets driver login using their Username and Password in text fields. Also allows to return to rider mode and allows new drivers to sign up.

Driver Sign Up Activity: ![](ui-mockup/DriverSignup.png)

Allows for new driver to sign up with their chosen Username and password. Also creates their profile with their name and phone number.

Driver Home Activity: ![](ui-mockup/DriverHome.png)

The main activity while the driver is logged in. Ride requests will appear as purple icons with the ZoomWroom logo on it. The driver's current location is also on the map as an icon with their profile picture on it. On the top are two icons, one to bring up the Driver's ride history and the other to view their profile.

Driver History Fragment: ![](ui-mockup/DriverHistory.png)

The history shows all of the completed rides associated to the driver's account. Each entry in the list has the passenger's name and picture, the destination and distance traveled, the date that the ride was completed, and the total fare the driver received.

Driver Profile Fragment: ![](ui-mockup/DriverProfile.png)

The profile shows the driver's picture, name, and contact info. Differing from the rider profile, the driver profile also shows their rating: the total number of "thumbs ups" received subtracted by the number of "thumbs downs" received. The driver is also allowed to edit their contact information in the same way as a rider.

Driver Request Detail Fragment: ![](ui-mockup/DriverProfile.png)

After clicking on a drive request icon, the details of the ride is shown at the bottom. This includes the ride requestor's profile information, such as phone number, profile picture, and name. Other details included are starting and stopping points and the estimated fare for the journey. The map will also change to reflect the rider's start and end points, starting from the car icon and ending at the flag icon. The driver's current location is also shown on this map with their profile picture icon. The driver can go back to the home map by pressing the red arrow button, and can accept the ride request by pressing the green button.

Driver Pending Accept Fragment: ![](ui-mockup/DriverPendingAccept.png)

The driver waits on an answer from the requestor, and must wait for the request to be accepted or denied before going back to the home map.

Driver Ride Accepted Fragment: ![](ui-mockup/DriverRideAccepted.png)

The passenger has accepted the ride request and the driver gets notified about it. Now the driver must drive to the designated pickup location.

Driver En Route Fragment: ![](ui-mockup/DriverEnRoute.png)

As the driver drives to the pickup location and towards the destination, the map will update with the driver's gps location.

Driver Arrived Fragment: ![](ui-mockup/DriverArrived.png)

When the driver has gotten close enough to the destination the "En Route" button will turn into a "Finish Ride" button

QR Scan Activity: ![](ui-mockup/QRScan.png)

After clicking the finish ride button, the camera is opened on the driver's device and will scan for a QR code

QR Scanned Fragment: ![](ui-mockup/QRReceived.png)

The QR code has been automatically recognized and a text box opens up notifying the driver how much they have received in QR Bucks.