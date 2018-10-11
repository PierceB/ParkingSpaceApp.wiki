#### The process to updating whether a parking bay is occupied.

To update whether a parking bay is full or empty the program on the server needs to:
- Fetch a snapshot of the live-stream from the camera mounted by the parking lot.
- Fetch all the information about the parking bays in that specific parking lot, example BayID's and coordinates for  each corner of the bay relative to the snapshot.
- Use this coordinate information to crop the larger snapshot to only show the specific parking bay in question, the parking bay is not guaranteed to be a rectangle.
- Parse that cropped image to the classifier.
- Take that result and update the status of the that Parking bay in the database.

This process must be repeated for each parking bay in the parking lot.

One iteration of the sequence for the Image cropper and classifier: 
![](https://raw.githubusercontent.com/PierceB/ParkingSpaceApp/master/Diagrams/Sequence%20Diagram%20for%20Image%20cropper.png)

The class diagram for the image cropper and classifier:
![](https://github.com/PierceB/ParkingSpaceApp/blob/master/Diagrams/ClassDiagram.png) 

