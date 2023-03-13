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


# 3. Klassendiagramm

> Dieser Abschnitt soll ein fachliches Klassendiagramm mit entsprechender textueller Erklärung der Klassen und deren Aufgaben beinhalten. Orientieren Sie sich an dem in Workshop 2 besprochenen Beispiel-Klassediagramm (Terminverwaltung)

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

> Dieser Abschnitt soll die Kernfunktionalitäten des Webapps ahand eines GUI Prototyps darstellen. Erstellen Sie dazu einfache GUI Mockups und beschreiben Sie diesen. Analog gezeichnete Sketches sind ausdrücklich erlaubt, achten Sie auf Lesbarkeit und eine angemessene Qualität der eingebundenen Scans.

# 7. Projektplan

> Dieser Abschnitt soll die Aufteilung der Verantwortlichkeiten im Projektteam beschreiben und einen groben Zeitplan mit Meilensteinen beinhalten. Dieser Zeitplan soll folgende Fragestellungen beantworten:
> - In welchen Inkrementen wird das System implementiert (wann sind diese Inkremente fertig und welche Funktionalität ist in ihnen umgesetzt?) Bitte beachten Sie, dass ein Inkrement ein qualitätsgesichertes, lauffähiges Stück Software darstellt.
> - Welche anderen Aufgaben werden bis wann erledigt?

## Responsibilities
- Jamie _frontend_
- REDACTED-4 and REDACTED-3 _backend_: database, services, rest connections to frontend and Raspberry Pi
- REDACTED-2 _Raspberry Pi_
- deneb _Arduino_
