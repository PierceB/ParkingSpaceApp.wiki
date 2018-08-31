# Server
The server will be used to store data about the parking spaces available in all the parking lots. Admin must be able to retrieve this data from the server. The server will also send this data to the user mobile app so that the user can see where they can park. Along with this data, the server must store information about the administrators for security purposes.

## Database
The database, at the moment, will have 5 tables. Each table has a specific use and will contribute in the running of the system. The design of the database is likely to change as the group progresses through the project. The tables are:
* ACCOUNTS
* CAMPUS
* PARKING_LOTS
* PARKING_SPACE
* PARKING_LOG
### Accounts
This table is there to keep track of who has access to the web app. It stores data that isn't accounted for in the 'mysql.user' table. This information will be entered by an admin when they are registering the account. The columns that make up this table are:
* ACCOUNT_ID: this is the primary key of the table.
* ACCOUNT_USERNAME: this is the username associated with the account.
* ACCOUNT_EMAIL: this stores the admin's email address.
* ACCOUNT_IS_ADMIN: this is to indicate whether the account is an admin's account. This can be used to verify whether an account that has been registered belongs to an admin that is on the system to prevent users from adding unauthorized persons to the database.
* ACCOUNT_FNAME: this stores the admin's first name.
* ACCOUNT_SURNAME: this stores the admin's surname.

### Campus
The Campus table stores information about the various campuses where the system will be implemented. This allows the system to be used in more places than just one. The columns that make up this table are:
* CAMPUS_ID: this is the primary key of the table.
* CAMPUS_NAME: this stores the name of the campus.
* CAMPUS_ADDRESS: this stores the address of the campus.

### Parking Lots
This table stores information about the parking lots where this system will be implemented. This will make it easy to link parking spaces to their respective parking lots. The columns that make up this table are:
* LOT_ID: this is the primary key of the table.
* LOT_NAME: this stores the name of the parking lot.
* LOT_LOCATION: this stores the location of the parking lot in the campus. The format is yet to be decided.
* CAMPUS_ID: this stores the id of the campus which the parking lot is found in.
* LOT_ALL: this is a boolean value that's used to see who's allowed to park in there. This shows that anyone can park in the parking lot.
* LOT_FIRST_YEAR: this is a boolean value that shows that first year students are allowed to park in the parking lot.
* LOT_SECOND_YEAR: this is a boolean value that shows that second year students are allowed to park in the parking lot.
* LOT_THIRD_YEAR: this is a boolean value that shows that third year students are allowed to park in the parking lot.
* LOT_FOURTH_YEAR: this is a boolean value that shows that fourth year students are allowed to park in the parking lot.
* LOT_POST_GRAD: this is a boolean value that shows that post graduate students are allowed to park in the parking lot.
* LOT_STAFF: this is a boolean value that shows that staff members are allowed to park in the parking lot.
* LOT_VISITORS: this is a boolean value that shows that visitors are allowed to park in the parking lot.
* LOT_PART_TIME: this is a boolean value that shows that part time students are allowed to park in the parking lot.

### Parking Space
The Parking Space table is the to store each parking space after it has been evaluated by the classifier. This is where the user can find out whether a parking space is empty or taken. The columns that make up this table are:
* PARK_ID: this is the primary key of the table.
* LOT_ID: this shows which parking lot the space is found in.
* PARK_COORD: this stores the coordinates of the parking space with respect to the parking lot.
* PARK_IS_OPEN: this is a boolean value that shows whether the parking space is free or not.

### Parking Log
This table stores a log of all parking spaces so that if an admin user wants to check the stats about a parking lot, they can just access this table. The columns that make up this table are:
* LOG_ID: this is the primary key of the table.
* LOT_ID: this shows which parking lot that the log is linked to.
* LOG_DATE: this stores the date when the log was recorded.
* LOG_TIME: this stores the time when the log was recorded.
* LOG_OPEN: this stores the number of open parking spaces.

### UML Diagram
Here's a UML diagram with all the tables, columns and relationships among the tables.

![](https://github.com/PierceB/ParkingSpaceApp/blob/master/Database/dbfinaldiagram.png)