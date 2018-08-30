# Architecture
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