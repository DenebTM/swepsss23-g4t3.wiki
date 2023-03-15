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
- `admins`
- `gardeners`
- `users`
- `visitors`
- `sensor stations` (Arduino)
- `access points` (Raspberry Pi)

## Use-case-diagramm
[Use_Case_Diagram.pdf](uploads/afd2aeb82b824405488490a4b48e08a5/Use_Case_Diagram.pdf)

## Use Cases Per Actor

In the following, actors are written in `code font` to distinguish them from other nouns.

### Actor: Gardener

**Change transmission intervals:**
- **Precondition**: User role=gardener, SS is assigned to `gardener`
- **Process**: `gardener` selects `sensor station`, clicks edit, types in the new transmission interval in the right field, and confirms
- **Success**: message “Updated successfully” is displayed. From the moment of update, the AP start sending data at the new interval
- **Unsuccessfully**: Error message “Something went wrong while editing the sensor station, try again.”
- **Involved classes**: User, Accesspoint, SensorStation

**Adjust thresholds:**
- **Precondition**: User role=gardener, SS is assigned to `gardener`
- **Process**: `gardener` selects `sensor station`, clicks edit, types in the new thresholds for the categories they would like to change, and confirms
- **Success**: message “Updated successfully” is displayed and thresholds are adjusted
- **Unsuccessfully**: error message “Something went wrong while updating the sensor thresholds, try again.”
- **Involved classes**: User, SensorStation

**Delete images:**
- **Precondition**: User role=gardener, `sensor station` is assigned to `gardener`, and there are pictures in a given image gallery
- **Process**: `gardener` selects photo to delete, clicks on delete button, and confirms
- **Success**: message “Deleted successfully” is displayed and delete photos are not visible any more in the image gallery
- **Unsuccessfully**: error message “The picture could not be deleted. Please try again.”
- **Involved classes**: SensorStation, User



### Actor: User

**Login:**
- **Precondition**: system is running, `user` who wants to log in already exists
- **Process**: `user` is on login page, types in username and password, clicks login button
- **Success**: `user` is logged in and sees the dashboard
- **Unsuccessfully**: Error message is displayed and the `user` stays on the login page
- **Involved classes**: User

**Logout:**
- **Precondition**: `user` is logged in, system is running
- **Process**: `user` clicks logout button
- **Success**: `user` is logged out and sees login page
- **Unsuccessfully**: a message “Unable to log out” is displayed 
- **Involved classes**: User

**Select plants to display:**
- **Precondition**: `user` is logged in, system is running
- **Process**: `user` clicks library on sideboard, there they can choose plants to add to their dashboard
- **Success**: message “Plant added successfully to your dashboard” and when returning to dashboard, `user` sees added plants
- **Unsuccessfully**: plants aren’t added to dashboard, shouldn’t happen; if so retry button to add plant
- **Involved classes**: User, SensorStation

### Actor: Visitor

**View plant image gallery by scanning QR-code:**
- **Precondition**: system is running, QR code was generated by an `admin`, printed out, and is visible on plant
- **Process**: `visitor` scans QR-code with phone
- **Success**: `visitor` sees image gallery corresponding to plant
- **Unsuccessfully**: The `visitor` will either see an error message from their QR code scanner or browser, or be redirected to an error page stating that the scanned link isn’t available 
- **Involved classes**: SensorStation

**Upload photographs:**
- **Precondition**: `visitor` scanned QR - code successfully parsed
- **Process**: `visitor` clicks on button to upload photo, selects photo, and confirms
- **Success**: message “Upload successful” is displayed and the added photo is in the image gallery
- **Unsuccessfully**: upload is stopped after a certain amount of time and the `visitor` sees the upload screen again
- **Involved classes**: SensorStation


### Actor: Access point
**Pair with web server**
- **Precondition**: system is running, web server is running
- **Process**: `access point` starts _config_ script and connects to the web server via WiFi and IP address
- **Success**: `access point` establishes connection to web server
- **Unsuccessfully**: connection is not established, `admin` is notified about it

**Pair with multiple `sensor station`s (Arduinos)**
- **Precondition**: system is running, BLE is active, `sensor station`s are running
- **Process**: `access point` searches for `sensor station` to connect to and saves the connection in the database
- **Success**: connection is established and `sensor station` (information) is stored in the database
- **Unsuccessfully**: connection is not established, `admin` is notified about it

**Detect if sensor goes down**
- **Precondition**: system is running, BLE is active, `sensor station` is down
- **Process**: `access point` doesn’t get new information from the `sensor station`
- **Success**: `access point` notifies web server that `sensor station` is down and triggers audiovisual output from the `sensor station`
- **Unsuccessfully**: `access point` is also down and `admin` is notified about it

**Submit data to web server**
- **Precondition**: system is running, Bluetooth is active, data was received from `sensor station`
- **Process**: `access point` sends data to web server via WiFi
- **Success**: web server receives data
- **Unsuccessfully**: web server doesn’t receive data and `admin` is notified

**Delete sensor data after successful transmission**
- **Precondition**: system is running, AP connection to web server is active, data was received from `sensor station`
- **Process**: `access point` deletes data after receiving confirmation of successful transmission
- **Success**: `access point` sends data, receives confirmation, and deletes database entries
- **Unsuccessfully**: confirmation is not received, `access point` saves data for now

**Create log file about communication between sensor stations and web server**
- **Precondition**: system is running, `access point` is connected to web server, and `sensor station` is active
- **Process**: `access point` logs all connection data and saves it into a log file
- **Success**: `access point` saves log file
- **Unsuccessfully**: log file is not saved. Data is missing or log file destroyed

### Actor: Sensor station

**Search for an access point to pair with (via BLE) when a button is pressed**
- **Precondition**: system is running
- **Process**: button is pressed to enter pairing mode
- **Success**: `sensor station` is paired with `access point`
- **Unsuccessfully**: `sensor station` is not paired, `admin` is notified

**Transmit data to paired access point**
- **Precondition**: system is running, connection to `sensor station` active
- **Process**: `sensor station` sends data to `access point` via BLE
- **Success**: data gets transferred and saved in `access point`
- **Unsuccessfully**: data is not sent, `admin` is notified

**Read data from sensors**
- **Precondition**: system is running
- **Process**: `sensor station` gathers and prepares data
- **Success**: data is read and processed
- **Unsuccessfully**: data is not processed, `admin` is notified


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