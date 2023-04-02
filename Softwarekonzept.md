The following document summarises the project architecture, use cases, documentation diagrams, and implementation plan.

[[_TOC_]]

# 1. System Overview

The aim of this project is to enable non-gardeners to grow plants by integrating intelligent greenhouses in their homes or workplaces. The system should monitor the plants’ environment and communicate boundary violations audio-visually.

The main object of this software is to enable the supervision of greenhouses without the help of professional gardeners. To this end, the system is divided into three parts. The sensor station is an Arduino microcontroller which constantly monitors sensor data consisting of humidity, air pressure, temperature, air quality, soil moisture, and light intensity. A status variable in the sensor station indicates whether these values are normal, too high, or too low. The ranges of values allowed in each category are determined by the gardeners. 

Every sensor station is connected to one access point via Bluetooth LE and sends its data to this access point at regular time intervals. The access points are implemented via Raspberry Pis which are intended to cover certain spaces in buildings, e.g., a certain room. They receive data from one or more sensor stations, aggregate them, and send them at configurable time intervals to the central backend. The access points also write a log file. 

Users can have one of the roles of administrator, gardener, or user. Admins have the rights of every other role. Gardeners can set the time interval in which their assigned access points send data, adjust the ranges of acceptable sensor values, and manage the photo gallery for plants in their assigned greenhouses. Users can log in and select plants to see in a central dashboard. Admins can manage users, sensor stations, assign a UUID to a greenhouse, and print out a corresponding QR-Code which can be attached to the greenhouse so that its photo gallery can be accessed without logging in. Admins also manage access points and assign greenhouses to gardeners.

For simplicity, communication between the backend and access point is unidirectional, with the access point being the initiator of each transmission. Actions that are initiated on the backend - such as configuration changes or requests to add a greenhouse - are communicated to the access point by means of regular polling.


# 2. Use Cases

This section summarises use cases for the developed software.

## Actors
- `admins`: Admins can manage users, sensor stations, assign a UUID to a greenhouse, and print out a corresponding QR-Code which can be attached to the greenhouse so that its photo gallery can be accessed without logging in. Admins also manage access points and assign greenhouses to gardeners. Admins also have all functionallity of gardeners and users.
- `gardeners`: Gardeners can set the time interval in which they get data from their assigned sensor stations, adjust thresholds of sensor values, and manage the photo gallery for plants in their assigned greenhouses. 
- `users`: Users can log in and select plants to see in a central dashboard. 
- `visitors`: Can scan a QR code to see and upload photos of plants
- `access points` (Raspberry Pi): handles communication between backend/frontend and sensor stations, collects data from sensorstation and sends it according to a adjustable timeinterval to the frontend
- `sensor stations` (Arduino): constantly monitor sensor data consisting of humidity, air pressure, temperature, air quality, soil moisture, and light intensity. 


## Use Case Diagram
[Use_Case_Diagram.pdf](uploads/afd2aeb82b824405488490a4b48e08a5/Use_Case_Diagram.pdf)

## Use Cases Per Actor

In the following, the actors in each use case are written in `code font` to distinguish them from other nouns.

### Actor: Admin
**Monitor sensor data from all access points**
- **Precondition**: UserRole=ADMIN
- **Process**: `admin` views dashboard and sees the data from all the `access points`
- **Success**: data is loaded from the `web server` and shown in the frontend
- **Unsuccessfully**: page with the data is unreachable
- **Involved classes**: User, AccessPoint

**Manage users**
- **Precondition**: UserRole=ADMIN
- **Process**: `admin` opens the page to manage users, then chooses to either edit, add, delete, or set roles.
- **Success**: message "edited/added/deleted/set roles successfully" is displayed and changes to the chosen `user` are stored persistently in the database
- **Unsuccessfully**: error message "Something went wrong while editing/adding/deleting/setting the roles of the user, please try again." and changes are not saved in the database
- **Involved classes**: User

**Manage greenhouses**
- **Precondition**: UserRole=ADMIN
- **Process**: `admin` calls page to manage sensor stations, then chooses to either edit, add or delete a `sensor station`.
- **Success**: message "edited/added/deleted successfully" is displayed, changes to `sensor station` are stored persistently in the database
- **Unsuccessfully**: error message "Something went wrong while editing/adding/deleting sensor station, please try again.", changes are not saved in the database
- **Involved classes**: User, SensorStation

**Manage access points**
- **Precondition**: UserRole=ADMIN
- **Process**: `admin` calls page to manage `access points`, then chooses to either edit, add or delete.
- **Success**: message "edited/added/deleted successfully" is displayed, changes to `access point` are stored persistently in the database
- **Unsuccessfully**: error message "Something went wrong while editing/adding/deleting greenhouse, please try again.", changes are not saved in the database
- **Involved classes**: User, AccessPoint

**Start search for sensor stations on access point**
- **Precondition**: UserRole=ADMIN
- **Process**: `admin` calls page to manage `access points`, then clicks on "search for sensor stations".
- **Success**: message "searching for sensor stations..." is displayed, `access point` receives instruction to start search
- **Unsuccessfully**: error message "Something went wrong while searching for sensor stations, please try again."
- **Involved classes**: User, SensorStation, Accesspoint

**Link access point to sensor station**
- **Precondition**: UserRole=ADMIN
- **Process**: `admin` views page to manage `access points`, clicks on "add sensor station" and chooses from available `sensor stations`
- **Success**: message "successfully added sensor station" is displayed and the changes to `sensor station` and `access point` are stored persistently in the database
- **Unsuccessfully**: error message "Something went wrong while adding greenhouse, please try again.", changes are not saved in the database
- **Involved classes**: User, SensorStation

**Assign greenhouses to gardeners**
- **Precondition**: UserRole=ADMIN
- **Process**: `admin` opens page to manage sensor stations, selects a specific `sensor station`, clicks on assign `gardener`, then chooses `gardener`
- **Success**: message "assigned gardener successfully" is displayed, changes to `sensor station` and `gardener` are stored persistently in the database
- **Unsuccessfully**: error message "Something went wrong while assigning gardener to greenhouse, please try again.", changes are not saved in the database
- **Involved classes**: User, SensorStation

**Print URL as QR-Code**
- **Precondition**: UserRole=ADMIN
- **Process**: `admin` opens page to manage sensor stations, selects a specific `sensor station`, then clicks on "print QR-Code"
- **Success**: an image containing the QR-Code is downloaded
- **Unsuccessfully**: error message "Something went wrong while printing QR-Code, please try again.", changes are not saved in the database
- **Involved classes**: User, SensorStation

**Assign UUID to sensor station**
- **Precondition**: UserRole=ADMIN, person who approaches the sensor station is assumed to be an admin and not just a random user
- **Process**: `admin` flips the dip switch, UUID is assigned automatically
- **Success**: UUID is updated persistently in database
- **Unsuccessfully**: UUID is not saved in the database, error message "sensor station could not be initialized" is displayed on admin main page
- **Involved classes**: SensorStation

**View system logs**
- **Precondition**: UserRole=ADMIN
- **Process**: `admin` calls page to view system logs
- **Success**: page to display system logs appears
- **Unsuccessfully**: page to display system logs is unreachable
- **Involved classes**: User

### Actor: Gardener

**Change transmission intervals:**
- **Precondition**: UserRole=GARDENER, `sensor station` is assigned to `gardener`
- **Process**: `gardener` selects `sensor station`, clicks edit transmission interval, types in the new transmission interval, and confirms
- **Success**: message "Updated successfully" is displayed. From the moment of update, the AP start sending data at the new interval
- **Unsuccessfully**: error message "Something went wrong while editing the transmission interval, please try again."
- **Involved classes**: User, AccessPoint, SensorStation

**Adjust thresholds:**
- **Precondition**: UserRole=GARDENER, `sensor station` is assigned to `gardener`
- **Process**: `gardener` selects `sensor station`, clicks edit, types in the new thresholds for the categories they would like to change, and confirms
- **Success**: message "Updated successfully" is displayed and thresholds are adjusted
- **Unsuccessfully**: error message "Something went wrong while updating the threshold values, please try again."
- **Involved classes**: User, SensorStation

**Delete images:**
- **Precondition**: UserRole=GARDENER, `sensor station` is assigned to `gardener`, and there is at least one picture in the image gallery for a given sensor station
- **Process**: `gardener` selects photo to delete, clicks on the delete button, and confirms
- **Success**: message "Deleted successfully" is displayed and deleted photos are no longer visible in image gallery
- **Unsuccessfully**: error message "Something went wrong while deleting the pictures, please try again."
- **Involved classes**: SensorStation, User

### Actor: User

**Login:**
- **Precondition**: System is running, `user` who wants to log in already has an enabled account
- **Process**: `user` is on login page, types in username and password, and clicks the login button
- **Success**: `user` is logged in and sees the dashboard
- **Unsuccessfully**: Error message (either wrong password or username) is displayed, stay on login page
- **Involved classes**: User

**Logout:**
- **Precondition**: `user` is logged in, system is running
- **Process**: `user` clicks the logout button
- **Success**: `user` is logged out and sees login page
- **Unsuccessfully**: -
- **Involved classes**: User

**Select plants to display:**
- **Precondition**: `user` is logged in, system is running
- **Process**: `user` clicks on filter button at top of dashboard and can select plants to view in the dashboard overview
- **Success**: the user only sees summary statistics for the selected plants
- **Unsuccessfully**: an error message will be displayed and the user can try again
- **Involved classes**: User, SensorStation

### Actor: Visitor

**View plant image gallery by scanning QR-code:**
- **Precondition**: System is running, QR code was generated by an admin, printed out, and is visible on plant
- **Process**: `visitor` scans QR-code with phone
- **Success**: `visitor` sees image gallery corresponding to plant
- **Unsuccessfully**: The `visitor` will either see an error message from their QR code scanner or browser, or be redirected to an error page stating that the scanned link is not available
- **Involved classes**: SensorStation

**Upload photographs:**
- **Precondition**: `visitor` scanned a QR code which was successfully parsed and directed the user to an image gallery
- **Process**: `visitor` clicks on button to upload photo, selects photo, and confirms
- **Success**: message "Upload successful" is displayed and the uploaded photo is visible in the image gallery
- **Unsuccessfully**: upload is stopped after a certain amount of time and the `visitor` sees the image gallery screen again with an error message and without the uploaded photo
- **Involved classes**: SensorStation

### Actor: Access point

**Pair with web server**
- **Precondition**: `web server` is running, `access point` is on and not yet connected to the `web server`
- **Process**: `access point` starts _config_ script and connects to the `web server` via WiFi using a set IP address, `Admin` needs to approve connection
- **Success**: `access point` establishes connection to `web server`
- **Unsuccessfully**: Connection is not established and this is saved in the error log of the `access point`
- **Involved classes**: AccessPoint, AuditLogEntry

**Pair with multiple sensor stations (Arduinos)**
- **Precondition**: System is running, BLE is active, sensor stations are running
- **Process**: `access point` searches for `sensor station` to connect with, sends list of available `sensor stations` to backend, `admin` chooses `sensor station` to connect, backend saves the connection in the database
- **Success**: Connection is established and information about the `sensor station` is stored in the database of the `access point`. Any existing connections to other sensor stations are not modified.
- **Unsuccessfully**: Connection is not established and this is saved in the error log of the `access point`
- **Involved classes**: AccessPoint, AuditLogEntry, SensorStation

**Detect if sensor goes down**
- **Precondition**: System is running, BLE is active, and a previously connected `sensor station` has one or more sensors defect
- **Process**: `access point` does not get new information from the `sensor station` for one specific sensor
- **Success**: `access point` notifies `web server` that one specific sensor of `sensor station` is down and triggers audiovisual output from the `sensor station`
- **Unsuccessfully**: if the `sensor station` is down, same result as success, but without audiovisual signal
- **Involved classes**: AccessPoint, SensorStation

**Submit data to web server**
- **Precondition**: System is running, BLE is active, data has been received from at least one sensor station
- **Process**: `access point` sends data to `web server` via WiFi
- **Success**: web server receives data
- **Unsuccessfully**: web server does not receive data and admins will be notified
- **Involved classes**: AccessPoint

**Delete sensor data after successful transmission**
- **Precondition**: System is running, connection to web server is active, data was received from sensor station
- **Process**: `access point` deletes data after receiving confirmation of successful transmission
- **Success**: `access point` sends data, receives a confirmation that is was received, and deletes database entries
- **Unsuccessfully**: Confirmation is not received and `access point` saves data for now
- **Involved classes**: AccessPoint, SensorValues

**Create log file about communication with sensor stations and web server**
- **Precondition**: System is running, connection to both the `web server` and at least one sensor station is active
- **Process**: `access point` logs all connection data
- **Success**: `access point` saves log entries persistently into a log file
- **Unsuccessfully**: log file is not updated: data is missing or log file destroyed
- **Involved classes**: AccessPoint, AuditLogEntry

### Actor: SensorStation

**Search for an access point to pair with (via BLE) when a button is pressed**
- **Precondition**: System is running
- **Process**: Button is pressed to enter pairing mode
- **Success**: `sensor station` is paired with access point
- **Unsuccessfully**: `sensor station` is not paired and a notification is shown in the frontend
- **Involved classes**: SensorStation, AccessPoint

**Transmit data to paired access point**
- **Precondition**: System is running, connection to sensor station active
- **Process**: `sensor station` sends data to `access point` via BLE
- **Success**: data is transferred and saved in the `access point`
- **Unsuccessfully**: data is either not sent or not received and admins are notified in the frontend
- **Involved classes**: SensorStation, AccessPoint

**Read data from sensors**
- **Precondition**: System is running
- **Process**: `sensor station` gathers and prepares data
- **Success**: Data is read and processed
- **Unsuccessfully**: Data is not processed and admins are notified
- **Involved classes**: SensorStation, AccessPoint, User


# 3. Class Diagram
![Class_Diagram](uploads/82da5b75c554166348f7bdec905a2555/Class_Diagram.png)

## Notes:
1. The transmission interval is not used by the sensor station itself, but by the access point to determine when to send its data to the web server on a per-station basis. This is also the period over which sensor data will be aggregated.
2. Internally on the sensor station, there will be an “OK” and “WARNING” status for each sensor. At each transmission interval, the access point will check its aggregate data against the configured bounds, and send a message to the station containing the status for each sensor.



# 4. Software Architecture [WIP]

Sequence diagram - Establish connection and data transfer
[SequenceDiagram_ConnectionAndDataTransfer.pdf](uploads/39419966362d17b3d9adf1a6778d2df8/SequenceDiagram_ConnectionAndDataTransfer.pdf)

Sequence diagram - Photo upload
[SequenceDiagram_PictureUpload.pdf](uploads/2efbf00669f7183efb7c23f4cfc33418/SequenceDiagram_PictureUpload.pdf)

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

GUI development was split into three distinct phases:
| Phase   | Figma Link | Summary   | Issue     |
| ------- | ---------- |---------- | --------- |
|  1      | [Initial Moodboard](https://www.figma.com/file/VgiLQXOQHe01luw6bmkFoD/Wireframes-Mood-Board?node-id=0%3A1) |  Initial ideas, comparison with existing products, and rough app structure | #1   |
|  2      | [Structural Wireframes](https://www.figma.com/file/xzK8shKu0CYUE641UjDb01/Structural-Wireframes?node-id=11-1833&t=Nhf0pAR7MktXgj4g-0)  |  Add page structure and hierarchy, links, and UI components (Material Design) | #13  |
|  3      | High-Fidelity Wireframes (`WIP`)  |  Add colour scheme, icons, and spacing considerations | #18  |

## Screenshots
The main screens of the structural wireframes are shown below. See the [Figma project](https://www.figma.com/file/xzK8shKu0CYUE641UjDb01/Structural-Wireframes?node-id=53344-41152&t=OZ6cA3kNpwso3JbV-0) for all screens. The colour scheme, icons, and consistent spacing will be defined in #18 .

![image](uploads/5d503cc69f5e8436e9d63ce2b0c9dcb4/image.png)


## Design Considerations [WIP]

Four key areas were considered in the design: usability, accessibility, responsiveness, and brand identity. The design is loosely based on Google's [Material Design v2](https://m2.material.io/) implemented with [Material UI](https://mui.com/).

### Usability

- All references to individual users, access points, or sensor stations should be hyperlinked to the relevant settings page (for users with permission to view these pages).
- Every Promise must have a `.catch` handler (enforced with linter rules) and  a timeout, and display the caught errors to the user.

### Accessibility

- Status changes must be indicated with icon or textual indicators (As well as colour changes) to support colour-blind users. Text and colour contrast ratio should be evaluated with automated tools for accessibility.
- All images must have a useful alt-text defined
- The accessibility of each merge to main should be tested for accessibility with Lighthouse
- Dark mode and screen reader integration outside the scope of this project and therefore not officially supported.

### Responsiveness

The sidebar is collapsible and grid layouts are implemented with breakpoints to support multiple screen resolution. The frontend should be tested on screens of size 360×800px, 1366×768px, and 1920×1080.

### Brand Identity

[to add: how the design represents PlantHealth in an attractive and consistent way: colour scheme, logo, consistent UI/UX across web and mobile devices]

# 7. Project plan (Timeline)
![projektplan_final](uploads/e3231ebd8342bab4d65fbcfa7f2056b5/projektplan_final.png)

## Responsibilities

| Name               | Tasks           |
| ------------------ | --------------- |
| REDACTED-2     |  Raspberry Pi   |
| REDACTED-3  |  Spring Backend |
| deneb         |  Arduino        |
| REDACTED-1          |  Frontend       |
| REDACTED-4 |  Spring Backend |