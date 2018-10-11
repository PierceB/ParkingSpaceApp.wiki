## Description of program procedures

The process from when the image gets captured to when it lets the user know which parking spots are available has a few steps to it.
In this document we will look at these steps in some more depth and how they all interact with each other.

Below in the diagram the steps are labeled 1-7. 

![](https://raw.githubusercontent.com/PierceB/ParkingSpaceApp/master/ProcessOverview(1).png)

**Admin web app**: The admin web app is hosted on a website which allows the admin to update the databases as necessary.
 - Process 1: The web admin can update the Accounts table to add more admins.
 - Process 2: The web admin can add/update information in the ParkingLot and Campus tables.
 - Process 3: The web admin can add/update the coordinates for the parking bays in ParkingSpots

**Server**: The server hosts the programs required to classify if a parking bay is full or not and the program to pre-process any data required.

_Cropper_:
 - Process 4: This process takes the feed from the camera and takes a snapshot of it. It then fetches the coordinates for each parking bay ,in that parking lot, from the ParkingSpots table. It then crops the images based on these coordinates.
 - Process 5: Once the image is cropped the image is passed onto the classifier along with the corresponding parking bayID.

_Classifier_:
 - Process 6: The classifier decides if the parking bay in the picture has a vehicle occupying it and then updates the ParkingSpots tables vacancy status.

**Mobile App**: The mobile app is what the end user will use to check which parking spots are available in each parking lot.
 - Process 7: The mobile app fetches the ParkingLot and ParkingSpot from the databases and displays the relevant information in a GUI for the user to find open parking spots.

**Camera**: The camera provides a live feed of the parking lot to the server and to the web admin panel.

The sequence of events for the above process: 
![](https://github.com/PierceB/ParkingSpaceApp/blob/master/Diagrams/Sequence%20diagram%20for%20parking%20space%20app.png)