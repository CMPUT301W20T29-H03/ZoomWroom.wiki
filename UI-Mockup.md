# UI Mockup

## Jump to

* [Drivers](#Driver)

* [Riders](#Rider)


### Main page

<img src="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/MainPage3.png
" width="400" height="800" />

This is the main page where user can choose between rider or driver mode. There will always be a link that the user can switch back and forth if they change their mind.

## Driver

### Driver Login Activity: 


<img src="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/DriverLogin3.png" width="400" height="800" />

Displays app logo with "DRIVER" specified. Lets driver login using their Username and Password in text fields. Also allows to return to rider mode and allows new drivers to sign up.


### Driver Sign Up Activity: 


<img src="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/DriverSignUp3.png" width="400" height="800"  />

Allows for new driver to sign up with their chosen Username and password. Also creates their profile with their name and phone number.


### Driver Home Activity: 


<img src="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/DriverHome.png" width="400" height="800" />

The main activity while the driver is logged in. Ride requests will appear as purple icons with the ZoomWroom logo on it. The driver's current location is also on the map as an icon with their profile picture on it. On the top are two icons, one to bring up the Driver's ride history and the other to view their profile.


### Driver Profile Fragment:


<img src="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/DriverProfile.png" width="400" height="800"/>

The profile shows the driver's picture, name, and contact info. Differing from the rider profile, the driver profile also shows their rating: the total number of "thumbs ups" received subtracted by the number of "thumbs downs" received. The driver is also allowed to edit their contact information in the same way as a rider.


### Driver Request Detail Fragment:


<img src="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/RequestDetail.png" width="400" height="800" />

After clicking on a drive request icon, the details of the ride is shown at the bottom. This includes the ride requestor's profile information, such as phone number, profile picture, and name. Other details included are starting and stopping points and the estimated fare for the journey. The map will also change to reflect the rider's start and end points, starting from the car icon and ending at the flag icon. The driver's current location is also shown on this map with their profile picture icon. The driver can go back to the home map by pressing the red arrow button, and can accept the ride request by pressing the green button.


### Driver Pending Accept Fragment:


<img src="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/DriverPendingAccept.png" width="400" height="800" />

The driver waits on an answer from the requestor, and must wait for the request to be accepted or denied before going back to the home map.


### Driver Ride Accepted Fragment:



<img src="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/DriverRideAccepted.png" width="400" height="800" />

The passenger has accepted the ride request and the driver gets notified about it. Now the driver must drive to the designated pickup location.


### Driver En Route Fragment:



<img src="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/DriverEnRoute.png" width="400" height="800"/>

As the driver drives to the pickup location and towards the destination, the map will update with the driver's gps location.


### Driver Arrived Fragment:



<img src="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/DriverArrived.png" width="400" height="800"/>

When the driver has gotten close enough to the destination the "En Route" button will turn into a "Finish Ride" button


### QR Scan Activity:



<img src="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/QRScan.png" width="400" height="800" />

After clicking the finish ride button, the camera is opened on the driver's device and will scan for a QR code


### QR Scanned Fragment:



<img src="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/QRReceived.png" width="400" height="800" />

The QR code has been automatically recognized and a text box opens up notifying the driver how much they have received in QR Bucks.

## Rider

### Rider Login Screen:

<img src="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/RiderLogin3.png" width = "400" height="800" />

Displays the app logo in "USER" mode. The option to switch into driver mode is at the bottom. Let's users log in. Users also have the choice to sign up

### Rider SignUp Screen:

<img src="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/RiderSignup3.png" width = "400" height="800" />

Sign up for riders. They can either fill out the input and sign up successfully to lead into the rider home screen or go back to the rider login page. 

### Rider Home Screen:

<img src ="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/UserHome.png" width = "400" height="800" />

Displays user profile in the top right corner and a create a ride button at the bottom. Clicking on the profile will lead to another screen for editing or viewing profile. Create a ride button will prompt a fragment to start a ride activity.

### User Edit Profile:

<img src ="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/UserEditPage.png" width = "400" height="800" />

User will have the option to edit email address, username and phone number. The checkmark at the top right corner will save all new data and the X will cancel any input.

### User Geo Location:

<img src ="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/UserGeoLocation.png" width = "400" height="800" />

User will tap on either "Where are you going?" or "From where?" then a location on the map in order to process the location. If pressed on a landmark (HUB Mall), the text will be replaced. Estimated fare will be calculated and displayed as a hint for user to input estimated fare or a higher fare.

### User Input Location:

<img src ="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/UserInputLocation.png" width = "400" height="800" />

User will input location in "Where are you going?" and "From where?". Estimated fare will be calculated and displayed as a hint for user to input estimated fare or a higher fare.

### User Pending:

<img src ="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/UserPending.png" width = "400" height="800" />

Status will be pending as User is waiting for a driver to accept request. User will be able to cancel the request.

### User Accepted:

<img src ="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/UserDriverAccepted.png" width = "400" height="800" />

Status will be accepted and Driver information will pop up. Username will appear below the name which will be clickable to display Driver contact information and rating. Rider can still cancel or confirm the request. 


### User Waiting for Driver:

<img src ="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/UserRideAccepted.png" width = "400" height="800" />

Status will be accepted and Driver information will pop up. Username will appear below the name which will be clickable to display Driver contact information and rating. Rider can still cancel or confirm the request. 

### User Ride in Progress:

<img src ="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/UserInProgress.png" width = "400" height="800" />

Rider will no longer be able to cancel the ride. Instead, there is a button for the rider to confirm that the request is complete.

### User Ride Complete:

<img src ="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/UserComplete.png" width = "400" height="800" />

Displays the app logo with a thank you message. There are three buttons: the first will generate a QR code, the second the user is able to rate the driver and the third will lead back to the main page. Rider will not be allowed to click on third button until first button is pressed.

### User QR Bucks:

<img src ="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/UserQRBucks.png" width = "400" height="800" />

Displays the app logo with generated QR code for Driver to scan. Complete button will bring it back to the "Complete" page. 

### User QR Bucks:

<img src ="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/UserRating.png" width = "400" height="800" />

Displays the Driver profile picture and name. Two buttons: thumbs up or thumbs down to rate the driver. Confirm button will bring it back to the "Complete" page.

### User Driver Contact Information:

<img src ="https://github.com/CMPUT301W20T29-H03/ZoomWroom/blob/master/doc/Images/ui-mockup/UserContactDriver.png" width = "400" height="800" />

Fragment will display Driver's name, username, profile picture, phone number and email address. Both phone number and email address is highlighted blue for rider to click on and call or email immediately.













