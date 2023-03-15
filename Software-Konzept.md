The following document summarises the project architecture, use cases, documentation diagrams, and implementation plan.

[[_TOC_]]

# 1. System Overview

The aim of this project is to enable non-gardeners to grow plants by integrating intelligent greenhouses in their homes or workplaces. The system should monitor the plants’ environment and communicate boundary violations audio-visually.

The main object of this software is to enable the supervision of greenhouses without the help of professional gardeners. To this end, the system is divided into three parts. The sensor station is an Arduino microcontroller which constantly monitors sensor data consisting of humidity, air pressure, temperature, air quality, soil moisture, and light intensity. A status variable in the sensor station indicates whether these values are normal, too high, or too low. The ranges of values allowed in each category are determined by the gardeners. 

Every sensor station is connected to one access point via Bluetooth LE and sends its data to this access point at regular time intervals. The access points are implemented via Raspberry Pis which are intended to cover certain spaces in buildings, e.g., a certain room. They receive data from one or more sensor stations, aggregate them, and send them at configurable time intervals to the central backend. The access points also write a log file. 

Users can have one of the roles of administrator, gardener, or user. Admins have the rights of every other role. Gardeners can set the time interval in which their assigned access points send data, adjust the ranges of acceptable sensor values, and manage the photo gallery for plants in their assigned greenhouses. Users can log in and select plants to see in a central dashboard. Admins can manage users, sensor stations, assign a UUID to a greenhouse, and print out a corresponding QR-Code which can be attached to the greenhouse so that its photo gallery can be accessed without logging in. Admins also manage access points and assign greenhouses to gardeners.


# 2. Use Cases

This section summarises use cases for the developed software.

## Actors
- `admins`
- `gardeners`
- `users`
- `visitors`
- `sensor stations` (Arduino)
- `access points` (Raspberry Pi)

## Use Case Diagram
[Use_Case_Diagram.pdf](uploads/afd2aeb82b824405488490a4b48e08a5/Use_Case_Diagram.pdf)

## Use Cases Per Actor

In the following, actors are written in `code font` to distinguish them from other nouns.

### Actor: Admin


**Monitor sensor data from all access points**
- **Precondition**: UserRole=ADMIN 
- **Process**: admin views dashboard with all data from the access points
- **Success**: page with the data is called and appears
- **Unsuccessfully**: page with the data is unreachable
- **Involved classes**: User, AccessPoint 

**Manage users**
- **Precondition**: UserRole=ADMIN
- **Process**: admin calls page to manage users, then chooses to either edit, add, delete or set roles. 
- **Success**: message "edited/added/deleted/set roles successfully" is displayed and changes to user are stored persistently in the database
- **Unsuccessfully**: error message "Something went wrong while editing/adding/deleting/setting the roles of the user, try again.", changes are not saved in the database
- **Involved classes**: User

**Manage greenhouses**
- **Precondition**: UserRole=ADMIN
- **Process**: admin calls page to manage greenhouses, then chooses to either edit, add or delete.
- **Success**: message "edited/added/deleted successfully" is displayed, changes to greenhouse are stored persistently in the database
- **Unsuccessfully**: error message "Something went wrong while editing/adding/deleting greenhouse, try again.", changes are not saved in the database
- **Involved classes**: User, SensorStation

**Manage access points**
- **Precondition**: UserRole=ADMIN
- **Process**: admin calls page to manage access points, then chooses to either edit, add or delete.
- **Success**: message "edited/added/deleted successfully" is displayed, changes to access point are stored persistently in the database
- **Unsuccessfully**: error message "Something went wrong while editing/adding/deleting greenhouse, try again.", changes are not saved in the database
- **Involved classes**: User, AccessPoint

**Start search for sensor stations on access point**
- **Precondition**: UserRole=ADMIN 
- **Process**: admin calls page to manage access points, then clicks on "search for greenhouses".
- **Success**: message "searching for greenhouses..." is displayed, access point receives instruction to start search
- **Unsuccessfully**: error message "Something went wrong while searching for greenhouses, try again."
- **Involved classes**: User, SensorStation

**Link access point to sensor station**
- **Precondition**: UserRole=ADMIN
- **Process**: admin calls page to access points, clicks on "add greenhouse" and chooses from available greenhouses
- **Success**: message "added greenhouse successfully" is displayed, changes to greenhouse and access point are stored persistently in the database
- **Unsuccessfully**: error message "Something went wrong while adding greenhouse, try again.", changes are not saved in the database
- **Involved classes**: User, SensorStation

**Assign greenhouses to gardeners**
- **Precondition**: UserRole=ADMIN
- **Process**: admin calls page to manage greenhouses, selects a specific greenhouse, clicks on assign gardener, then chooses gardener
- **Success**: message "assigned gardener successfully" is displayed, changes to greenhouse and gardener are stored persistently in the database
- **Unsuccessfully**: error message "Something went wrong while assigning gardener to greenhouse, try again.", changes are not saved in the database
- **Involved classes**: User, SensorStation

**Print URL as QR-Code**
- **Precondition**: UserRole=ADMIN 
- **Process**: admin calls page to manage greenhouses, selects a specific greenhouse, then clicks on "print QR-Code" 
- **Success**: a file containing the QR-Code is downloaded as image
- **Unsuccessfully**: error message "Something went wrong while printing QR-Code, try again.", changes are not saved in the database
- **Involved classes**: User, SensorStation

**Assign UUID to sensor station**
- **Precondition**: UserRole=ADMIN, Person who approaches the sensor station is assumed to be an admin and not just a random user
- **Process**: Admin flips the dip switch, UUID is assigned automatically
- **Success**: UUID is updated persistently in database
- **Unsuccessfully**: UUID is not saved in the database, error message "sensor station could not be initialized" is displayed on admin main page
- **Involved classes**: SensorStation

**View system logs**
- **Precondition**: UserRole=ADMIN 
- **Process**: admin calls page to view system logs
- **Success**: page to display system logs appears
- **Unsuccessfully**: page to display system logs is unreachable
- **Involved classes**: User

### Actor: Gardener

**Change transmission intervals:**
- **Precondition**: UserRole=GARDENER, SS is assigned to you 
- **Process**: gardener selects sensor station, clicks edit, types in the new transmission interval in the right field and confirms
- **Success**: message "Updated successfully" is being displayed, from the moment when the AP sends data the next time, the new interval is being transmitted to the AP
- **Unsuccessfully**: error message "Something went wrong while editing the sensor station, try again."
- **Involved classes**: User, AccessPoint, SensorStation

**Adjust thresholds:**
- **Precondition**: UserRole=GARDENER, SS is assigned to you 
- **Process**: gardener selects senso rstation, clicks edit, types in the new thresholds for the categories he would like to change and confirms
- **Success**: message "Updated successfully" is being displayed, thresholds are adjusted
- **Unsuccessfully**: error message "Something went wrong while editing the sensor station, try again."
- **Involved classes**: User, SensorStation

**Delete images:**
- **Precondition**: UserRole=GARDENER, sensor station is assigned to you and there are pictures in the image gallery
- **Process**: gardener selects photo to delete, clicks on delete-button and confirms
- **Success**: message "Deleted successfully" is being displayed, delete photos are not visible anymore in image gallery
- **Unsuccessfully**: error message "Something went wrong while deleting the pictures, try again."
- **Involved classes**: SensorStation, User



### Actor: User

**Login:**
- **Precondition**: System is running, user who wants to log in exists already
- **Process**: User is on login page, types in username and password, clicks login-button
- **Success**: User is being logged in, sees user dashboard
- **Unsuccessfully**: Error message (either wrong password or username) is displayed, stay on login page
- **Involved classes**: User

**Logout:**
- **Precondition**: User is logged in, system is running
- **Process**: User clicks logout-button
- **Success**: user is being logged out, sees login page
- **Unsuccessfully**: -
- **Involved classes**: User

**Select plants to display:**
- **Precondition**: User is logged in, system is running
- **Process**: User clicks library on sideboard, there he can choose plants to add to his dashboard
- **Success**: message "Plant added successfully to your dashboard" and when returning to dashboard, user sees added plants
- **Unsuccessfully**: plants aren’t added to dashboard, shouldn’t happen; if so retry button to add plant
- **Involved classes**: User, SensorStation

### Actor: Visitor

**View plant image gallery by scanning QR-code:**
- **Precondition**: System is running, QR code was generated from admin, printed out and is visible on plant
- **Process**: Visitor scans QR-code with phone
- **Success**: Visitor sees image gallery corresponding to plant
- **Unsuccessfully**: Either not working at all or being redirected to an error page, that the scanned link isn’t available 
- **Involved classes**: SensorStation

**Upload photographs:**
- **Precondition**: Visitor scanned QR - code successfully
- **Process**: Visitor clicks on button to upload photo, selects photo and confirms
- **Success**: message "Upload successful" is being displayed, added photo is in image gallery
- **Unsuccessfully**: upload is being interrupted after a certain amount of time and visitor sees image gallery again, without his photos added
- **Involved classes**: SensorStation


### Actor: Access point
**Pair with web server**
- **Precondition**: System is running, web server is running
- **Process**: Access point starts config.yaml file and connects to the web server via wifi and IP address
- **Success**: Access point establishes connection to web server
- **Unsuccessfully**: Connection is not established, admin is notified about it
- **Involved classes**: Access Point, web server, admin

**Pair with multiple sensor stations (Arduinos)**
- **Precondition**: System is running, Bluetooth is active, sensor stations are running
- **Process**: Access point searches for sensor station to connect to and saves the connection in the database
- **Success**: Connection is established and sensor station (information) is stored in the database
- **Unsuccessfully**: Connection is not established, admin is notified about it
- **Involved classes**: Access Point, web server, admin, sensor station

**Detect if sensor goes down**
- **Precondition**: System is running, Bluetooth is active, sensor stations are down
- **Process**: Access point doesn’t get new information from the sensor station
- **Success**: Access point notifies web server that sensor station is down, starts audiovisual information on sensor station
- **Unsuccessfully**: Access Point is also down. Admin is notified about it
- **Involved classes**: Access Point, web server, admin, sensor station

**Submit data to web server**
- **Precondition**: System is running, Bluetooth is active, data was received from sensor station
- **Process**: Access point sends data to web server via wifi
- **Success**: Web server receives data
- **Unsuccessfully**: Web server doesn’t receive data. Admin is notified
- **Involved classes**: Access Point, web server

**Delete sensor data after successful transmission**
- **Precondition**: System is running, connection to web server is active, data was received from sensor station
- **Process**: Access point deletes data after confirming success of transmission
- **Success**: Access point sends data, receives confirmation and deletes database entries
- **Unsuccessfully**: Confirmation is not received, access point saves data for now
- **Involved classes**: Access Point, web server

**Create log file about communication with sensor stations and web server**
- **Precondition**: System is running, connection to web server and sensor stations is active
- **Process**: Access point logs all connection data and saves it into a log file
- **Success**: Access point saves log file
- **Unsuccessfully**: Log file is not saved. Data is missing or log file destroyed
- **Involved classes**: Access Point

### Actor: SensorStation

**Search for an access point to pair with (via BLE) when a button is pressed**
- **Precondition**: System is running
- **Process**: Button is pressed to enter pair mode
- **Success**: SensorStation is paired with access point
- **Unsuccessfully**: SensorStation is not paired, admin gets notified
- **Involved classes**: SensorStation, Access Point, Admin

**Transmit data to paired access point**
- **Precondition**: System is running, connection to sensor station active
- **Process**: Sensor station sends data to access point via BLE
- **Success**: Data gets transferred and saved in access point
- **Unsuccessfully**: data is not sent, admin gets notified
- **Involved classes**: SensorStation, Access Point, Admin

**Read data from sensors**
- **Precondition**: System is running
- **Process**: Sensor station gathers and prepares data
- **Success**: Data is read and processed
- **Unsuccessfully**: Data is not processed, admin gets notified
- **Involved classes**: Access Point, Admin


### Actor: User

**Login:**
- **Precondition**: System is running, user who wants to log in exists already
- **Process**: User is on login page, types in username and password, clicks login-button
- **Success**: User is being logged in, sees user dashboard
- **Unsuccessfully**: Error message (either wrong password or username) is displayed, stay on login page
- **Involved classes**: User

**Logout:**
- **Precondition**: User is logged in, system is running
- **Process**: User clicks logout-button
- **Success**: user is being logged out, sees login page
- **Unsuccessfully**: -
- **Involved classes**: User

**Select plants to display:**
- **Precondition**: User is logged in, system is running
- **Process**: User clicks library on sideboard, there he can choose plants to add to his dashboard
- **Success**: message “Plant added successfully to your dashboard” and when returning to dashboard, user sees added plants
- **Unsuccessfully**: plants aren’t added to dashboard, shouldn’t happen; if so retry button to add plant
- **Involved classes**: User, SensorStation

### Actor: Visitor

**View plant image gallery by scanning QR-code:**
- **Precondition**: System is running, QR code was generated from admin, printed out and is visible on plant
- **Process**: Visitor scans QR-code with phone
- **Success**: Visitor sees image gallery corresponding to plant
- **Unsuccessfully**: Either not working at all or being redirected to an error page, that the scanned link isn’t available 
- **Involved classes**: SensorStation

**Upload photographs:**
- **Precondition**: Visitor scanned QR - code successfully
- **Process**: Visitor clicks on button to upload photo, selects photo and confirms
- **Success**: message “Upload successful” is being displayed, added photo is in image gallery
- **Unsuccessfully**: upload is being interrupted after a certain amount of time and visitor sees image gallery again, without his photos added
- **Involved classes**: SensorStation


### Actor: Access point
**Pair with web server**
- **Precondition**: System is running, web server is running
- **Process**: Access point starts config.yaml file and connects to the web server via wifi and IP address
- **Success**: Access point establishes connection to web server
- **Unsuccessfully**: Connection is not established, admin is notified about it
- **Involved classes**: Access Point, web server, admin

**Pair with multiple sensor stations (Arduinos)**
- **Precondition**: System is running, Bluetooth is active, sensor stations are running
- **Process**: Access point searches for sensor station to connect to and saves the connection in the database
- **Success**: Connection is established and sensor station (information) is stored in the database
- **Unsuccessfully**: Connection is not established, admin is notified about it
- **Involved classes**: Access Point, web server, admin, sensor station

**Detect if sensor goes down**
- **Precondition**: System is running, Bluetooth is active, sensor stations are down
- **Process**: Access point doesn’t get new information from the sensor station
- **Success**: Access point notifies web server that sensor station is down, starts audiovisual information on sensor station
- **Unsuccessfully**: Access Point is also down. Admin is notified about it
- **Involved classes**: Access Point, web server, admin, sensor station

**Submit data to web server**
- **Precondition**: System is running, Bluetooth is active, data was received from sensor station
- **Process**: Access point sends data to web server via wifi
- **Success**: Web server receives data
- **Unsuccessfully**: Web server doesn’t receive data. Admin is notified
- **Involved classes**: Access Point, web server

**Delete sensor data after successful transmission**
- **Precondition**: System is running, connection to web server is active, data was received from sensor station
- **Process**: Access point deletes data after confirming success of transmission
- **Success**: Access point sends data, receives confirmation and deletes database entries
- **Unsuccessfully**: Confirmation is not received, access point saves data for now
- **Involved classes**: Access Point, web server

**Create log file about communication with sensor stations and web server**
- **Precondition**: System is running, connection to web server and sensor stations is active
- **Process**: Access point logs all connection data and saves it into a log file
- **Success**: Access point saves log file
- **Unsuccessfully**: Log file is not saved. Data is missing or log file destroyed
- **Involved classes**: Access Point

### Actor: SensorStation

**Search for an access point to pair with (via BLE) when a button is pressed**
- **Precondition**: System is running
- **Process**: Button is pressed to enter pair mode
- **Success**: SensorStation is paired with access point
- **Unsuccessfully**: SensorStation is not paired, admin gets notified
- **Involved classes**: SensorStation, Access Point, Admin


**Transmit data to paired access point**
- **Precondition**: System is running, connection to sensor station active
- **Process**: Sensor station sends data to access point via BLE
- **Success**: Data gets transferred and saved in access point
- **Unsuccessfully**: data is not sent, admin gets notified
- **Involved classes**: SensorStation, Access Point, Admin

**Read data from sensors**
- **Precondition**: System is running
- **Process**: Sensor station gathers and prepares data
- **Success**: Data is read and processed
- **Unsuccessfully**: Data is not processed, admin gets notified
- **Involved classes**: Access Point, Admin


# 3. Class Diagram

![SE23_G4T3_UML-Class_Diagram.drawio](uploads/d6fe8753b8c854e57f224e8f246083af/SE23_G4T3_UML-Class_Diagram.drawio.png)

# 4. Software Architecture [WIP]

> Dieser Abschnitt soll die Bausteinsicht (Komponenten des Systems), Laufzeitsicht (Abläufe und Beziehungen zwischen den Komponenten) und Verteilungssicht (vlg. Beschreibung der technischen Infrastruktur des Systems und deren Beziehung zu den Komponenten) basierend auf dem arc42[¹] Template dokumentieren. 
Fertigen Sie zu Beginn des Projektes ein entsprechendes Komponentendiagramm des Systems, sowie Sequenzdiagramme (Laufzeitsicht) für die Kommunikation zwischen den unterschiedlichen Systemteilen an. Ergänzen Sie in der Endversion am Ende des Projektes Diagramme für die Verteilungssicht des Systems.

[¹]: https://arc42.org (Zugriff: 17.02.2023)

# 5. Resiliency
- T1: If the Raspberry Pi cannot reach the sensor station, then handle as in T5. If the sensor station cannot communicate with the Pi for a set time, then the sensor station should emit a beep code to inform people in the vicinity, as this information cannot be conveyed via the web app without a connection to the Raspberry Pi.
- T2: Handle interrupted communication as in T1, T3, and T5. Rely on the database’s internal resiliency mechanisms for data consistency. Do not keep old sensor values on sensor stations for retransmission, as they are not all too important. 
- T3: Use a heartbeat mechanism: if no message has been received for a set time, then assume that the Raspberry Pi is unreachable and show this to the user.
- T4: Set a timeout on all REST requests. If this timeout is exceeded, then show an informative message in the frontend and ask the user to try again later.
- T5: If the BLE connection is dropped, then the Raspberry Pi should attempt to reconnect. If this cannot be successfully done within a certain amount of time (same as T1), then the Pi should communicate this to the backend and a message should be shown in the web app.


# 6. GUI Prototype

An interactive Figma mood board is viewable [here](https://www.figma.com/file/VgiLQXOQHe01luw6bmkFoD/Wireframes-Mood-Board?node-id=0%3A1). The main body of the mood board is shown below:
![Wireframes_Mood_Board__1_](uploads/e4d8c1b543679d0d8d981c9720ce08c0/Wireframes_Mood_Board__1_.png)

# 7. Projektplan

> Dieser Abschnitt soll die Aufteilung der Verantwortlichkeiten im Projektteam beschreiben und einen groben Zeitplan mit Meilensteinen beinhalten. Dieser Zeitplan soll folgende Fragestellungen beantworten:
> - In welchen Inkrementen wird das System implementiert (wann sind diese Inkremente fertig und welche Funktionalität ist in ihnen umgesetzt?) Bitte beachten Sie, dass ein Inkrement ein qualitätsgesichertes, lauffähiges Stück Software darstellt.
> - Welche anderen Aufgaben werden bis wann erledigt?

![projektplan_first_try](uploads/eef4c0c83c40b21a728be5d72957c3da/projektplan_first_try.png)

## Responsibilities

| Name               | Tasks           |
| ------------------ | --------------- |
| REDACTED-2     |  Raspberry Pi   |
| REDACTED-3  |  Spring Backend |
| deneb         |  Arduino        |
| REDACTED-1          |  Frontend       |
| REDACTED-4 |  Spring Backend |