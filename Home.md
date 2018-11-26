# Parking Space App Wiki

![](https://github.com/PierceB/ParkingSpaceApp/blob/master/Diagrams/Final1.png)

### What is the parking space app for?

The goal of this project is to create an application which can be used to give guests and students a tool to easily see which parking spaces are available around the different campuses. 

The program works by having cameras setup around the campus parking lots which give a permanent live stream of the parking lots. The program takes the picture in the folder ImageCropper/WitsImages and chooses the picture which has the same name as the lotID and crops the image into each individual parking bay (the borders of the parking bays are marked by an admin in a web admin panel) which is fed into a classifier which decides if the parking bay is occupied or not. 

This all updates a database which stores the different parking spots information ,including if its occupied or not, which is then displayed to the user in an easily accessible way.

This project will be create an alternative to the normal magnet parking bay sensors. This will require less overhead to setup and will be able to work in outdoor areas.

For any questions/queries you can get a hold of one of the Wits designers developers or make a post on the issues page.