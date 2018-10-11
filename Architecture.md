# Architecture
## Admin Web Application
### Event Driven
An admin user makes a request to view live footage from the cameras installed in the various parking lots. The footage is there to be viewed by any admin user that is online and using the system to get work done.
### Client-Server
Admin users will be communicating with the server when sending input to the classifier. The server will then take the input received, process it through the classifier and store the output in the database.
## Mobile Application
### Event Driven
The database has information needed to make the application work. The user makes a request through the mobile app to view a parking lot and see whether there are available parking spaces or not. The server responds by sending then necessary data to the application.
### Model View Controller
This architecture will be used for the building blocks for the individual components of the system.

Model:
The database will serve as the model in this case.

View:
The view will be the content displayed on the application

Controller:
The PHP files that will be used to retrieve the necessary data from the server
### Client Server
The mobile application does not communicate with other devices. It only communicates with the server when necessary. The server will always be on and ready to respond to requests.

### Deployment 

The entire system will deployed on multiple devices. 

There will be the client access portal which will be on an android device, the web admin access portal which is a website hosted on the wits virtual machine, a mounted gopro camera and the Database and classifier will be located on the wits virtual machine. 

Deployment view: 
![](https://raw.githubusercontent.com/PierceB/ParkingSpaceApp/master/Diagrams/Deployment%20View.png)