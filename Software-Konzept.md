Software Konzept: Deadline V1 <b>16.03.2023</b>

[[_TOC_]]

# 1. Systemüberblick

The aim of this project is to enable non-gardeners to grow plants by integrating intelligent greenhouses in their homes or workplaces. The system should monitor the plants’ environment and communicate boundary violations audio-visually.

The main object of this software is to enable the supervision of greenhouses without the help of professional gardeners. To this end, the system is divided into three parts. The sensor station is an Arduino microcontroller which constantly monitors sensor data consisting of humidity, air pressure, temperature, air quality, soil moisture, and light intensity. A status variable in the sensor station indicates whether these values are normal, too high, or too low. The ranges of values allowed in each category are determined by the gardeners. 

Every sensor station is connected to one access point via Bluetooth LE and sends its data to this access point at regular time intervals. The access points are implemented via Raspberry Pis which are intended to cover certain spaces in buildings, e.g., a certain room. They receive data from one or more sensor stations, aggregate them, and send them at configurable time intervals to the central backend. The access points also write a log file. 

Users can have one of the roles of administrator, gardener, or user. Admins have the rights of every other role. Gardeners can set the time interval in which their assigned access points send data, adjust the ranges of acceptable sensor values, and manage the photo gallery for plants in their assigned greenhouses. Users can log in and select plants to see in a central dashboard. Admins can manage users, sensor stations, assign a UUID to a greenhouse, and print out a corresponding QR-Code which can be attached to the greenhouse so that its photo gallery can be accessed without logging in. Admins also manage access points and assign greenhouses to gardeners.


# 2. Use Cases

> Dieser Abschnitt gibt einen Überblick über die Akteuer und deren Anforderungen an das System. Hierzu soll ein Use Case Diagramm erstellt werden und mit entsprechenden textuellen Beschreibungen der Use Cases (Vorbedingung, Basisablauf, Alternativen, involvierte Klassen, vgl. Unterlagen Workshop 2) ergänzt werden. Orientieren Sie sich für diesen Abschnitt an den Folien aus Workshop 2 und dem in Workshop 2 besprochenen Beispiel (Terminverwaltung).

## Actors
- Admins
- Gardeners
- Users
- Guests
- Sensor station (Arduino)
- Access points (Raspberry Pi)

## Use-case-diagramm
[Use_Case_Diagram.vpd.pdf](uploads/d61197ce1582809a71cd47143e326363/Use_Case_Diagram.vpd.pdf)

## Use cases per actor
### Actor: Gardener

**Change transmission intervals:**
- **Precondition**:  Userrole=Gardener, SS is assigned to you 
- **Process**: gardener selects sensorstation, clicks edit, types in the new transmission interval in the right field and confirms
- **Success**: message “Updated successfully” is being displayed, from the moment when the AP sends data the next time, the new interval is being transmitted to the AP
- **Unsuccessfully**: error message “Something went wrong while editing the sensorstation, try again.”
- **Involved classes**: User, Accesspoint, Sensorstation

**Adjust thresholds:**
- **Precondition**:  Userrole=Gardener, SS is assigned to you 
- **Process**: gardener selects sensorstation, clicks edit, types in the new thresholds for the categories he would like to change and confirms
- **Success**: message “Updated successfully” is being displayed, thresholds are adjusted
- **Unsuccessfully**: error message “Something went wrong while editing the sensorstation, try again.”
- **Involved classes**: User, Sensorstation

**Delete images:**
- **Precondition**:  Userrole=Gardener, Sensorstation is assigned to you and there are pictures in the image gallery
- **Process**: gardener selects photo to delete, clicks on delete-button and confirms
- **Success**: message “Deleted successfully” is being displayed, delete photos are not visible anymore in image gallery
- **Unsuccessfully**: error message “Something went wrong while deleting the pictures, try again.”
- **Involved classes**: Sensorstation, User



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
- **Involved classes**: User, Sensorstation

### Actor: Visitor

**View plant image gallery by scanning QR-code:**
- **Precondition**: System is running, QR code was generated from admin, printed out and is visible on plant
- **Process**: Visitor scans QR-code with phone
- **Success**: Visitor sees image gallery corresponding to plant
- **Unsuccessfully**: Either not working at all or being redirected to an error page, that the scanned link isn’t available 
- **Involved classes**: Sensorstation

**Upload photographs:**
- **Precondition**:  Visitor scanned QR - code successfully
- **Process**: Visitor clicks on button to upload photo, selects photo and confirms
- **Success**: message “Upload successful” is being displayed, added photo is in image gallery
- **Unsuccessfully**: upload is being interrupted after a certain amount of time and visitor sees image gallery again, without his photos added
- **Involved classes**: Sensorstation


# 3. Klassendiagramm

![SE23_G4T3_UML-Class_Diagram.drawio](uploads/d6fe8753b8c854e57f224e8f246083af/SE23_G4T3_UML-Class_Diagram.drawio.png)

# 4. SW-Architektur

> Dieser Abschnitt soll die Bausteinsicht (Komponenten des Systems), Laufzeitsicht (Abläufe und Beziehungen zwischen den Komponenten) und Verteilungssicht (vlg. Beschreibung der technischen Infrastruktur des Systems und deren Beziehung zu den Komponenten) basierend auf dem arc42[¹] Template dokumentieren. 
Fertigen Sie zu Beginn des Projektes ein entsprechendes Komponentendiagramm des Systems, sowie Sequenzdiagramme (Laufzeitsicht) für die Kommunikation zwischen den unterschiedlichen Systemteilen an. Ergänzen Sie in der Endversion am Ende des Projektes Diagramme für die Verteilungssicht des Systems.

[¹]: https://arc42.org (Zugriff: 17.02.2023)

# 5. Resiliency
- T1: If the Raspberry Pi cannot reach the sensor station, then handle as in T5. If the sensor station cannot communicate with the Pi for a set time, then the sensor station should emit a beep code to inform people in the vicinity, as this information cannot be conveyed via the web app without a connection to the Raspberry Pi.
- T2: Handle interrupted communication as in T1, T3, and T5. Rely on the database’s internal resiliency mechanisms for data consistency. Do not keep old sensor values on sensor stations for retransmission, as they are not all too important. 
- T3: Use a heartbeat mechanism: if no message has been received for a set time, then assume that the Raspberry Pi is unreachable and show this to the user.
- T4: Set a timeout on all REST requests. If this timeout is exceeded, then show an informative message in the frontend and ask the user to try again later.
- T5: If the BLE connection is dropped, then the Raspberry Pi should attempt to reconnect. If this cannot be successfully done within a certain amount of time (same as T1), then the Pi should communicate this to the backend and a message should be shown in the web app.


# 6. GUI Prototyp

An interactive Figma mood board is viewable [here](https://www.figma.com/file/VgiLQXOQHe01luw6bmkFoD/Wireframes-Mood-Board?node-id=0%3A1).

The main body of the mood board is shown below:
![Wireframes_Mood_Board__1_](uploads/e4d8c1b543679d0d8d981c9720ce08c0/Wireframes_Mood_Board__1_.png)

# 7. Projektplan

> Dieser Abschnitt soll die Aufteilung der Verantwortlichkeiten im Projektteam beschreiben und einen groben Zeitplan mit Meilensteinen beinhalten. Dieser Zeitplan soll folgende Fragestellungen beantworten:
> - In welchen Inkrementen wird das System implementiert (wann sind diese Inkremente fertig und welche Funktionalität ist in ihnen umgesetzt?) Bitte beachten Sie, dass ein Inkrement ein qualitätsgesichertes, lauffähiges Stück Software darstellt.
> - Welche anderen Aufgaben werden bis wann erledigt?

![projektplan_first_try](uploads/eef4c0c83c40b21a728be5d72957c3da/projektplan_first_try.png)

## Responsibilities
- Jamie _frontend_
- REDACTED-4 and REDACTED-3 _backend_: database, services, REST connections to frontend and Raspberry Pi
- REDACTED-2 _Raspberry Pi_
- deneb _Arduino_
