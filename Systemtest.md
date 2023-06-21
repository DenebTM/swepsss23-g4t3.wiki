<sub><b>Hinweis:</b> Dieses Dokument wird auf Basis des Testprotokolls (=ausgefüllte Version der Liste der Testfälle) erstellt.</sub>

# 1. Ergebnis
**Fassen Sie das Ergebnis Ihres Systemtests zusammen - wann wurde der Test mit wie vielen Testfällen durchgeführt, wie viele Fehler wurden in welcher Kritikalität gefunden?**

Datum: 19.06.2023

Anzahl Testfälle: 28 Testcases (einige umfassen aber mehrere Aktionen)

Anzahl Fehler: 0

# 2. Funktionalität
**Welche Überdeckung weisen Ihre Testfälle auf? Setzen Sie dazu Ihre Testfälle mit den Use Cases in Beziehung.**

Unsere Testfälle decken sich ziemlich identisch mit den Use cases, in den Testcases wurden diese sogar noch etwas genauer dargelegt. Dadurch konnten wir eine sehr hohe Testabdeckung mit unseren Testcases erzielen.

**Sind Schnittstellen zu anderen Systemen mit Testfällen abgedeckt? Ergebnis?**

Natürlich wurden auch die Schnittstellen zum Arduino und zum Raspberry entsprechend getestet. In den Testcases findet man sowohl Tests zum Verbindungsaufbau, als auch zum Datentransfer zum Backend sowie Detektion von defekten Sensoren oder Werte außerhalb der Norm. Bei unseren Systemtests hat das gesamte System wie erwartet funktioniert.

# 3. Performanz, Fehlertoleranz und Stabilität
**Ist das Antwortverhalten des Systems im vereinbarten Rahmen?**

Das Antwortverhalten geht über wenige Sekunden nicht hinaus und ist daher im vereinbarten Rahmen.

**Reagiert das System in angemessener Weise auf Fehlerzustände (z.B. Neustart des Accesspoints, kurzfristiger Ausfall der Kommunikation zwischen Minirechner und zentralem Backend (etc.)?**

- **T1**: When the Raspberry Pi cannot reach the sensor station, it communicates this to the backend and the sensor station status is shown in the web app as "offline". Additionally, the sensor station blinks its LED in red to inform people in the vicinity of the issue. The connection is restored as soon as this becomes possible.
- **T2**: The Raspberry Pi's SQLite database remains intact even after multiple hard shutdowns.
- **T3**: After 60 seconds, the access point's status is changed to "offline" in the web interface.
- **T4**: The web app has a global error context so can display error messages. The REST API also returns appropriate error codes and messages.
- **T5**: When the Raspberry Pi cannot reach the sensor station, it communicates this to the backend and the sensor station status is shown in the web app as "offline".

**Reagiert Ihr System stabil auf fehlerhafte und attackierende Eingaben?**

Key points: we do not validate if someone tries to connect a "fake" sensor station. But that wasn't part of the task anyway.

**Ist sichergestellt, dass gelöschte/inaktive Benutzeraccounts, Access Points und Sensorstationen keine Auswirkungen auf vergangene Berichtszeiträume haben?**

Ab dem Zeitpunkt der Löschung sind keine weiteren Aktionen möglich, da Entitäten gänzlich mit einem hard delete aus der Datenbank gelöscht werden - vergangene Aktivitäten sind allerdings weiterhin über die Logs einsehbar.

@csav1658 @csaz3812 you know how the sensor station/access point controllers work and whether we always check the status before doing updates. e.g. if an access point is not yet confirmed then do we stop it from doing stuff? How?

I assume that once a user account is deleted, it no longer is registered by the user controller so can't do anything.

# 4. Usability
**Wird das Gesamtkonzept des Systems den Bedürfnissen der adressierten Zielgruppe gerecht?**

Das System bietet für alle Benutzergruppen verschiedene Funktionalitäten. Dem Softwarekonzept wurde entsprechend umgesetzt, dass einfache Benutzer die Möglichkeit haben sich zu allen Pflanzen im System Übersichten anzusehen, sowie auch die Fotogalerie. Die Fotogalerie ist auch zugänglich für Besucher ohne Zugangsdaten, dafür können sie einfach einen QR-Code an den Mini-Gewächshäusern abscannen und werden zur entsprechenden Fotogalerie weitergeleitet, dort können sie auch neue Fotos der Pflanze hochladen.

Für Gärtner bietet die Weboberfläche die Möglichkeit an, diese Fotogalerie nicht nur einzusehen, sondern auch Fotos wieder zu löschen, außerdem können sie das Datenabfrageintervall festlegen sowie die Sensor-Schwellenwerte anpassen. Bei Überschreitung der Grenzwerte ihrer Pflanzen sehen die Gärtner dies in der Weboberfläche sehr deutlich und können diese von Hand an der Sensorstation direkt wieder zurücksetzen.

Admins können nun eben genannte Benutzer verwalten sowie neue Sensorstationen und Gewächshäuser hinzufügen und ihre QR-Codes generieren. Zusätzlich sind sie dafür zuständig, den Gärtner ihre Gewächshäuser zuzuordnen. Sie haben zudem auch sämtliche Funktionen von Gärtnern und einfachen Benutzern.

# 5. Weiter Auffälligkeiten
**Führen Sie hier weiter Auffälligkeiten und noch zu leistende Arbeiten an.**

Uns sind keine Auffälligkeiten bekannt, das System erfüllt die Vorgaben aus dem Softwarekonzept. Natürlich wäre es bei bedarf noch um weitere Funktionen erweiterbar.