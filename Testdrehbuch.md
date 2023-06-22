<sub><b>Hinweis:</b> Diese Page versteht sich als Guideline und dient der Strukturierung des Testdrehbuchs und zugehörigen Testprotokolls. Diese Page definiert die Testdurchführung für die Integrationstests (und ist ein Vorschlag für die Abnahmetests). Zielgruppe sind die Verantwortlichen für die Durchführung der Integrationstests. Dieses Dokument kann durch Ergänzung der Abschnitte 3 und 4 auch als Testprotokoll verwendet werden.</sub>

[[_TOC_]]

# 1. Testvorbereitung
> Beschreiben Sie die erforderlichen Vorbereitungsschritte zur Ausführung der hier angeführten Tests.
> Eine beispilhafte Aufstellung ist nachfolgende angeführt.

## 1.1 Testdaten
Zu Testbeginn sind folgende Nutzer eingerichtet:

Username | Rolle | Passwort
--- | --- | ---  
<b>admin</b> | ADMIN | passwd
<b>elvis</b> | ADMIN | passwd
<b>susi</b> | GARDENER | passwd
<b>hans</b> | GARDENER | passwd
<b>peter</b> | GARDENER | passwd
<b>franz</b> | GARDENER | passwd
<b>max</b> | USER | passwd

Initialer Testdatenbestand: (Beispiele)
- Nutzerdaten (siehe oben), einschließlich weiterer Daten (Vor- und Nachname, Erstellungsdatum, E-Mail-Addresse)
- Ein access point
- Zwei dazu zugeordnete sensor stations
- Drei beispielhafte sensor values (Ober- bzw. Untergrenzen, jeweils den sensor stations zugeordnet)
- Vier beispielhafte measurements (Messdaten)

> <sub><ins>Hinweis:</ins> Sie sollten diese Daten zusätzlich in Form eines einfach zu importierenden Datenbank-Dumps bereitstellen.</sub>

## 1.2 Testeingangskriterien
Die Integrationstests können gestartet werden, wenn (z.B.)
1. Alle Entwicklertests erfolgreich abgeschlossen 
2. Alle Unit-Tests vollständig und erfolgreich ausgeführt wurden.
3. Software ist auf Arduino und Raspberry
4. Steckplan wurde korrekt nachgebaut

# 2. Testprotokoll
> Dieser Abschnitt soll bei Testdurchführung ausgefüllt werden
- Testdatum: <sub>(wann wurde getestet? ggf. Zeitraum)</sub>
- Tester: <sub>(wer hat getestet)</sub>
- Getestete Version: <sub>(z.B. GIT Tag)</sub>
- Testeingangskriterien erfüllt: ja/nein laut <sub>(Verweis auf E-Mail der Entwickler, Maventestprotokoll, ...)</sub>
- Testumgebung: <sub>(z.B. Anwendung lokal auf eigenem Rechner, Datenbank auf Server)</sub>

# 3. Testfälle
> <sub><ins>Hinweis:</ins> Die nachfoglenden Testfälle sind nur Beispiele. Erweitern Sie die Testfälle entsprechend Ihrer Konzeptbeschreibung und insbesondere der darin angeführten Use Cases. Vergessen Sie nicht darauf auch allgemeine (Filterung, Sortierung, etc.) funktionale und nicht-funktionale (Antwortzeiten, Stabilität, etc.) Anforderungen mit Ihren Testfällen abzudecken.</sub>

Die hier beschriebenen Testfälle decken die in der Konzeptbeschreibung angeführten Use Cases vollumfänglich ab. Weitere Testfälle wurden zur Überprüfung allgemeiner funktionaler Anforderungen ergänzt. Abweichungen von den erwarteten Ergebniszuständen wurden im Rahmen des durchgeführten Tests (vgl. ABschnitt 2, Testprotokoll) dokumentiert und entsprechend der nachfolgenden Einstufungen klassifiziert.
- <b>OK</b>: Keine Abweichungen gefunden.
- <b>Kosmetische Abweichungen</b>: Kleinere Layout Probleme: z.B. Zeilenumbrüche im TExt ungeschickt, Texte für Buttons zu lange, etc.
- <b>Mittlere Abweichungen</b>: Die Funktionalität ist grundsätzlich vorhanden, kann aber nur eingeschränkt benutzt werden, z.B. einige erwartete Einträge in einer Dropdownliste fehlen, Datenänderungen sind erst nach Schließen und wieder Öffnen eines Dialoges sichtbar, usw.
- <b>Große Abweichungen</b>: Die Funktionalität ist nicht benutzbar, z.B. Aktionsbuttons zeigen keine Reaktion, Daten werden nicht korrekt in die Datenbank geschrieben, etc.
- <b>System unbenutzbar</b>: Die Durchführung dieses Tests hinterlässt das System in einem unbenutzbaren Zustand, z.B. System stürtzt ab. Datenbank wird inkonsistent, Daten werden (ungeplant) gelöscht, etc.
## 3.1 Testfälle Login
<table>
  <tr>
    <th colspan="2">TC Auth 1.1: Login User</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Auth1</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>User (susi) is not logged in.</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>The user types in the URL localhost:8080.</li>
        <li>The login-mask appears.</li>
        <li>The user enters 'susi' and their password 'passwd' and clicks Login.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>The user is logged in.</li>
        <li>The user sees the dashboard.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Observed Deviations:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC Auth 1.2: Login User (wrong password)</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Auth1</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>The user (susi) is not logged in.</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>The user types in the URL localhost:8080.</li>
        <li>The login-mask appears.</li>
        <li>The user enters 'susi' and a wrong password and clicks Login.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected Result:</b></td>
    <td>
      <ul>
        <li>The user is not logged in.</li>
        <li>The login-mask continues to be displayed.</li>
        <li>An Error saying "Login Error Unauthorized" appears.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC Auth 1.3: Login deleted user</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Auth1</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>The User (susi) is logged out. The account of the user has been deactivated by an administrator.</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>The user types in the URL localhost:8080.</li>
        <li>The login-mask appears.</li>
        <li>The user enters the login data of a deleted user and clicks Login.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected Result:</b></td>
    <td>
      <ul>
        <li>The user is not logged in.</li>
        <li>The login-mask continues to be displayed.</li>
        <li>An Error saying "Login Error Unauthorized" appears.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
</table>

## 3.2 Testfälle Viewing data

<table>
  <tr>
    <th colspan="2">TC Viewing data 2.1: Monitor AP status</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Monitor sensor data from all access points</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>user is logged in</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>views dashboard and on the upper right side the status of all access points is visible</li> 
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>data is loaded correctly</li>
        <li>two green/yellow/red colored donuts are shown</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>
<table>
  <tr>
    <th colspan="2">TC Viewing data 2.2: Selecting Plants</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Selecting plants to display</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>user is logged in</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>choosing greenhouse to display from the sidebar</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>the user gets directed to a another page</li>
        <li>seeing summary statistics (graph of historic and donuts of current measurements) for the selected plant</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>

<table>
  <tr>
    <th colspan="2">TC Viewing data 2.3: Sorting data</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>View and filter xyz</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>user is logged in</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>navigate to table you want to view (f.e. access points, greenhouses, users or data table for greenhouse)</li>
        <li>search column name you want the table to be sorted </li>
        <li>click arrow up or down whether you want the sorting to be ascending or descending </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>whole list sorted according to the criteria is shown</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>


<table>
  <tr>
    <th colspan="2">TC Viewing data 2.4: Filtering data</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>View and filter xyz</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>user is logged in</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
       <li>navigate to table you want to view (f.e. access points, greenhouses, users or data table for greenhouse)</li>
        <li>search column name you want the table to filter by</li>
        <li>click on the three little dots beside the name</li>
        <li>choose filter</li>
        <li>type in / select filter criteria</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>Either whole list or filtered list of items according to criteria is being shown</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>

## 3.3 Testfälle Management Admin

<table>
  <tr>
    <th colspan="2">TC Admin Management 3.1: Manage Users</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Manage users</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>User has admin role and is logged in.</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>Admin opens the page to manage users</li>
        <li>Admin selects a user to edit, add, delete, or set roles</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>Success message is displayed.</li>
        <li>Changes to the user are stored persistently in the database.</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>

<table>
  <tr>
    <th colspan="2">TC Admin Management 3.2: Manage Greenhouses</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Manage Greenhouses</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>User has admin role</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>Admin calls the page to manage sensor station</li>
        <li>Admin chooses to add or delete a sensor station</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>Success message is displayed</li>
        <li>Changes to the sensor station are stored persistently in the database</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>

<table>
  <tr>
    <th colspan="2">TC Admin Management 3.3: Manage Access Points</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Manage access points</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td> User has admin role</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>Admin calls the page to manage access points</li>
        <li>Admin chooses to add, or delete an access point</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>Success message is displayed.</li>
        <li>Changes to the access point are stored persistently in the database.</li>
        <li>When deleting an AP, all connected greenhouses are deleted as well and after a page reload not visible anymore.</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>


## 3.4 Testfälle other Admin functionalities

<table>
  <tr>
    <th colspan="2">TC admin functionalities 4.1: Adding new greenhouse to access point</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Start search for sensor stations on access point and Link access point to sensor station</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>User has admin role</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>navigate to access points in sidebar</li>
        <li>click on symbol with the flower and the + sign</li>
        <li>pop up appears, access point is already chosen</li>
        <li>(maybe wait 5 sec) choose sensor station you want to add</li>
        <li>click confirm button</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>message "successfully added sensor station" is displayed</li>
        <li>the added greenhouse is now visible on all views</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>


<table>
  <tr>
    <th colspan="2">TC admin functionalities 4.2: Assign gardeners</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Assign greenhouses to gardeners</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>User has admin role</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>navigate to greenhouse in sidebar</li>
        <li>clicking on assign gardener</li>
        <li>chooses gardener to assign</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>message "assigned gardener successfully" is displayed</li>
        <li>list with gardeners now contains also newly assigned gardener</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>

<table>
  <tr>
    <th colspan="2">TC admin functionalities 4.3: View logs</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>view system logs</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>User has admin role</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>navigate to logs in sidebar</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>page to display system logs appears</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>

<table>
  <tr>
    <th colspan="2">TC admin functionalities 4.4: Generate QR-Code</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Print URL as QR-Code:</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>User has admin role</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>admin opens page to manage sensor stations</li>
        <li>selects a specific sensor station</li>
        <li>clicks on "print QR-Code”</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>an image containing the QR-Code is downloaded</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>

## 3.5 Testfälle Gardener functionallities
<table>
  <tr>
    <th colspan="2">TC Gardener functionalities 5.1: Change aggregation period</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Change aggregation period</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>User has gardener role, greenhouse is assigned to him</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>navigate to my greenhouse in sidebar</li>
        <li>click on greenhouse you want to edit</li>
        <li>click on edit button on the right, and scroll to the end of the table</li>
        <li>either use the little arrows or type in the aggregation period in seconds</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>aggregation period is adjusted</li>
        <li>from the moment of update, the AP starts sending data at the new interval</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>

<table>
  <tr>
    <th colspan="2">TC Gardener functionalities 5.2: Adjust thresholds</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Adjust thresholds</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>User has gardener role, greenhouse is assigned to him</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>navigate to my greenhouse in sidebar</li>
        <li>click on greenhouse you want to edit</li>
        <li>click on edit button on the right, in the line of sensor values you want to edit</li>
        <li>either use the slider or the little arrows or type in the new min/maxs</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>thresholds are adjusted</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>

<table>
  <tr>
    <th colspan="2">TC Gardener functionalities 5.3: Clear warnings</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Clear warnings on sensor station</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>Sensor values are outside the acceptable range for sensor station, sensor station gives audiovisual alert to inform people in the vicinity
</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>Gardener sees warning in web application, goes to sensor station</li>
        <li>Gardener sees/hears audio-visual alert</li>
        <li>Gardener ensures that everything is in order (e.g. watering soil, ventilating the room, raising the blinds)</li>
        <li>Gardener presses middle button on sensor station to clear the active warning</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>audiovisual alert shuts down, stays off</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>

<table>
  <tr>
    <th colspan="2">TC Gardener functionalities 5.4: Delete images</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Delete images</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>User has gardener role, greenhouse is assigned to him</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>navigate to greenhouse in sidebar</li>
        <li>click on greenhouse you want to edit</li>
        <li>click on gallery</li>
        <li>hover over photo you would like to delete</li>
        <li>click on the delete icon</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>message "Success, photo deleted" is displayed</li>
        <li>deleted photo is no longer visible in image gallery</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>

## 3.6 Testfälle Visitor actions

<table>
  <tr>
    <th colspan="2">TC Visitor 6.1: View plant image gallery</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>View plant image gallery by scanning QR-code</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>System is running, QR code was generated by an admin, printed out, and is visible on plant</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>visitor scans QR-code with phone (in our case just click greenhouse and then gallery)</li>
        <li>click to open link </li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li>visitor sees image gallery corresponding to plant</li>
        <li>visitor can scroll through pictures if wanted</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>

<table>
  <tr>
    <th colspan="2">TC Visitor 6.2: Upload photos</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Upload photographs</td>
  </tr>
  <tr>
    <td><b>Precondition:</b></td>
    <td>visitor scanned a QR code which was successfully parsed and directed the user to an image gallery (in our case use the link under admin home, generate QR code)</td>
  </tr>
  <tr>
    <td><b>Action:</b></td>
    <td>
      <ol>
        <li>click on browse files</li>
        <li>visitor selects photo to upload</li>
        <li>visitor confirms</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Expected result:</b></td>
    <td>
      <ul>
        <li> message "Upload complete" is displayed</li>
        <li>the uploaded photo is visible in the image gallery</li>
      </ul>
    </td>
  </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
 </table>

## 3.7 Testfälle Access point

<table>
    <tr>
      <th colspan="2">TC AP 7.1: Pair with web server</td>
    </tr>
    <tr>
      <td><b>Use Case:</b></td>
      <td>Pair with web server</td>
    </tr>
    <tr>
      <td><b>Precondition:</b></td>
      <td>The web server is running, and the access point is powered on but not yet connected to the web server.</td>
    </tr>
    <tr>
      <td><b>Action:</b></td>
      <td>
        <ol>
            <li>Start the configuration script on the access-point.</li>
            <li>Enter the values needed and a valid IP address of the web server</li>
            <li>The access point establishes a connection to the web server via Wi-Fi using the defined IP address</li>
            <li>The access point sends a connection request to the web server.</li>
            <li>The web server receives the connection request. → The access-point is displayed on the web page</li>
            <li>The web server administrator approves the connection request.</li>
            <li>The web server sends a confirmation message to the access point.</li>
            <li>The access point receives the confirmation message and acknowledges the successful connection.</li>
            <li>The access point is now online and polls for instructions from the web server</li>           
        </ol>
      </td>
    </tr>
    <tr>
      <td><b>Expected outcome:</b></td>
      <td>
        <ul>
          <li>Access point is connected and displayed on the web page</li>
        </ul>
      </td>
    </tr>
    <tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
  </table>

<table>
    <tr>
      <th colspan="2">TC AP 7.2: Pair with multiple sensor stations (Arduinos)</td>
    </tr>
    <tr>
      <td><b>Use Case:</b></td>
      <td>Pair with multiple sensor stations (Arduinos)</td>
    </tr>
    <tr>
      <td><b>Precondition:</b></td>
      <td>The system is running, Bluetooth Low Energy (BLE) is active, and the sensor stations (Arduinos) are powered on and ready and the access-point is connected to the web server.</td>
    </tr>
    <tr>
      <td><b>Action:</b></td>
      <td>
        <ol>
            <li>The admin sets the status of an access-point into ‘SEARCHING’.</li>
            <li>The access point discovers multiple sensor stations within range.</li>
            <li>The access point retrieves information about each available sensor station.</li>
            <li>The access point sends the list of available sensor stations to the backend server.</li>
            <li>After that the access-point has available sensorstations which can be assigned to him on the web-page.</li>
            <li>The access point establishes a connection with the chosen sensor station.</li>
            <li>The access point stores information about the connected sensor station in its database.</li>
            <li>The access point sends back the connection success back to the web server.</li>
            <li>Any existing connections to other sensor stations remain unaffected.</li>        </ol>
      </td>
    </tr>
    <tr>
      <td><b>Expected outcome:</b></td>
      <td>
        <ul>
          <li>Sensor stations are found and displayed on frontend.</li>
          <li>Sensor stations are connected to the access point and start collecting data</li>
        </ul>
      </td>
    </tr>
    <tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
  </table>

<table>
    <tr>
      <th colspan="2">TC AP 7.3: Detect if sensor goes down</td>
    </tr>
    <tr>
      <td><b>Use Case:</b></td>
      <td>Detect if sensor goes down</td>
    </tr>
    <tr>
      <td><b>Precondition:</b></td>
      <td>The system is running, Bluetooth Low Energy (BLE) is active, and the sensor station (Arduinos) is powered on and the access-point is connected to the web server.</td>
    </tr>
    <tr>
      <td><b>Action:</b></td>
      <td>
        <ol>
            <li>One sensor doesn't send values or the values go out of bounds.</li>
            <li>The access-point sends the error to the backend, and it will be displayed as an error.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td><b>Expected outcome:</b></td>
      <td>
        <ul>
          <li>The error is captured and displayed on the frontend.</li>
        </ul>
      </td>
    </tr>
    <tr>
      <td><b>Observed Deviations:</b></td>
      <td></td>
    </tr>
    <tr>
      <td colspan="2">[X] OK  [ ] Minor deviations [ ] Moderate deviations  [ ] Major deviations  [ ] System unusable</td>
    </tr>
  </table>

<table>
    <tr>
      <th colspan="2">TC AP 7.4: Send sensor data to backend</td>
    </tr>    
    <tr>
      <td><b>Use Case:</b></td>
      <td>Send sensor data to backend</td>
    </tr>
    <tr>
      <td><b>Precondition:</b></td>
      <td>The system is running, Bluetooth Low Energy (BLE) is active, and the sensor station (Arduinos) is powered on. The access-point is connected to the web server and the sensor station.</td>
    </tr>
    <tr>
      <td><b>Action:</b></td>
      <td>
        <ol>
            <li>The access-point is connected to a sensor station, and it has received values.</li>
            <li>After the aggregation period, the values are collected and sent to the web server.</li>
            <li>The web page retrieves the values and displays them.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td><b>Expected outcome:</b></td>
      <td>
        <ul>
          <li>The sensor data is successfully sent to the backend.</li>
          <li>The web page displays the received sensor values.</li>
        </ul>
      </td>
    </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
  </table>

<table>
    <tr>
      <th colspan="2">TC AP 7.4: Create log file</td>
    </tr>
    <tr>
      <td><b>Use Case:</b></td>
      <td>Create log file</td>
    </tr>
    <tr>
      <td><b>Precondition:</b></td>
      <td>The access-point is running.</td>
    </tr>
    <tr>
      <td><b>Action:</b></td>
      <td>
        <ol>
            <li>On startup of the access-point, the Python script will execute.</li>
            <li>If the 'audit.log' file does not already exist, it will be created.</li>
        </ol>
      </td>
    </tr>
    <tr>
      <td><b>Expected outcome:</b></td>
      <td>
        <ul>
          <li>An 'audit.log' file is created for logging purposes.</li>
        </ul>
      </td>
    </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
  </table>

## 3.8 Testfälle SensorStation

Apologies for the confusion. Here are the use cases formatted in HTML:

<table>
    <tr>
        <th colspan="2">TC SS 8.1: Search for an access point to pair with</th>
    </tr>
    <tr>
        <td><b>Use case:</b></td>
        <td>Search for an access point to pair with (via BLE) when a button is pressed</td>
    </tr>
    <tr>
        <td><b>Precondition:</b></td>
        <td>Sensor station is running. Access point is connected and status is 'SEARCHING' and its to sensor station and web server</td>
    </tr>
    <tr>
        <td><b>Process:</b></td>
        <td>
            <ol>
            <li>Outer right button is pressed to enter pairing mode</li>
            <li>The light of the sensor station will start blinking blue</li>
            <li>The sensor station will be sent to the web server and will be displayed</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td><b>Success:</b></td>
        <td>Sensor station is displayed on the web page</td>
    </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
</table>

<table>
    <tr>
        <th colspan="2">TC SS 8.2: Transmit data to paired access point</th>
    </tr>
    <tr>
        <td><b>Precondition:</b></td>
        <td>Sensor station is running and connected to access-point and the access point is connected to the web server</td>
    </tr>
    <tr>
        <td><b>Process:</b></td>
        <td>
            <ol>
            <li>Sensor station is connected to the access point</li>
            <li>Sensor station sends data to access point via BLE</li>
            <li>Access point gathers data accumulates it and sends it to the web server</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td><b>Success:</b></td>
        <td>Data is transferred and saved in the access point and displayed on the web page</td>
    </tr>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
</table>


<table>
    <tr>
        <th colspan="2">TC SS 8.3: Audio-visual alerts for sensor warnings and pairing success/error</th>
    </tr>
    <tr>
        <td><b>Precondition:</b></td>
        <td>Either sensor values above/below threshold over a certain period or pairing success/error</td>
    </tr>
    <tr>
        <td><b>Process:</b></td>
        <td>
            <ol>
                    <li>Sensor station gets notified to send audio-visual alert</li>
                    <li>Sensor station starts blinking specified in wiki which color code is which sensor</li>
            </ol>
        </td>
    </tr>
    <tr>
        <td><b>Success:</b></td>
        <td>Visual (LED) or auditory (speaker) signals are emitted by sensor station to signal an alert</td>
<tr>
    <td><b>Observed deviation:</b></td>
    <td></td>
  </tr>
  <tr>
    <td colspan="2">[X] OK  [ ] cosmetic deviations  [ ] moderate deviations [ ] severe deviation  [ ] System unusable</td>
  </tr>
    </tr>

</table>

## 3.9 Weiter nichtfunktionale Testfälle
> Führen Sie in diesem Abschnitt weitere Testfälle zur nachvollziehbaren und reproduzierbaren Überprüfung relevanter nichtfunktionaler ANforderungen an. Diese sind z.B.:
> - Tests zu Antwortzeiten
> - Konsistenz der Nutzeroberfläche
> - Stabilitätstests
# 4. Anhang
## 4.1 GLossar
## 4.2 Referenzierte Dokumente
<ul>
  <li>Software Konzept (Version, Datum)</li>
</ul>