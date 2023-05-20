<sub><b>Hinweis:</b> Dieses Dokument versteht sich als Guideline und dient der Strukturierung des Abnahmeberichts. Bitte halten Sie die in diesem Bericht zusammengefassten Beobachtungen, Kritiken, und Verbesserungsvorschläge in einer verständlichen und konstruktiven Art und Weise fest. Das Entwicklungsteam muss zu Ihrem Bericht schriftlich Stellung nehmen und gegebenenfalls Änderungen am System vornehmen. Wenn notwendig, untermauern Sie Ihren Bericht durch Screenshots.</sub>

# 1. Ergebnis
> Beschreiben Sie Ihr Vorgehen beim Abnahmetest (z.B. in Bezug auf die Übernahme des Systems und des Testdrehbuchs vom  Entwicklerteams, Anzahl der Testfälle, Testdaten).
>Fassen Sie das Ergebnis Ihres Systemtests zusammen und gehen Sie dabei auf Stärken und Schwächen des Systems ein.

# 2. Funtkionalität
> Prüfen Sie zumindest folgende Aspekte:
> - Sind alle versprochenen Funktionalität (vlg. Software Konzept) implementiert?
> - Funktioniert der Datenaustausch mit anderen Systemen?

# 3. Performanz, Fehlertoleranz und Stabilität
> Prüfen Sie zumindest folgende Aspekte:
> - Ist das Antwortverhalten des Systems im vereinbarten Rahmen?
> - Reagiert das System in angemessener Weise auf Fehlerzustände (z.B. Neustart des Accesspoints, kurzfristiger Ausfall der Kommunikation zwischen Minirechner und zentralem Backend (etc.)?
> - Reagiert Ihr System stabil auf fehlerhafte und attackierende Eingaben?
> - Ist sichergestellt, dass gelöschte/inaktive Benutzeraccounts, Access Points und Sensorstationen keine Auswirkungen auf vergangene Berichtszeiträume haben?

# 4. Usability
> Prüfen Sie, inwiefern das Gesamtkonzept des Systems den Bedürfnissen der adressierten Zielgruppe gerecht wird.

# 5. Testdrehbuch

## 5.1 Testfälle Login
<table>
  <tr>
    <th colspan="2">TC Auth1.1: Login User</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Login Nutzer</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Der Nutzer (user1) ist ausgeloggt.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Der Nutzer gibt die URL http://localhost:8080/ ein.</li>
        <li>Die Login-Maske erscheint.</li>
        <li>Der Nutzer gibt user1 und sein Nutzerpasswort passwd ein und klickt Login.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Der Nutzer ist eingeloggt.</li>
        <li>Der Nutzer sieht die Dashboardseite.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>große Abweichungen</td>
  </tr>
  <tr>
    <td colspan="2">[ ] OK  [ ] kosmetische Abweichungen [ ] mittlere Abweichungen  [ ] große Abweichungen [ ] System unbenutzbar</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="2">TC Auth1.2: Login User (Wrong Password)</td>
  </tr>
  <tr>
    <td><b>Use Case:</b></td>
    <td>Login Nutzer (Falsches Passwort)</td>
  </tr>
  <tr>
    <td><b>Ausgangszustand:</b></td>
    <td>Der Nutzer (user1) ist ausgeloggt.</td>
  </tr>
  <tr>
    <td><b>Aktion:</b></td>
    <td>
      <ol>
        <li>Der Nutzer gibt die URL http://localhost:8080/ ein.</li>
        <li>Die Login-Maske erscheint.</li>
        <li>Der Nutzer gibt user1 und ein falsches Nutzerpasswort ein und klickt Login.</li>
      </ol>
    </td>
  </tr>
  <tr>
    <td><b>Erwarteter Ergebniszustand:</b></td>
    <td>
      <ul>
        <li>Der Nutzer ist nicht angemeldet.</li>
        <li>Es erscheint eine Fehlermeldung "Benutzername und Passwort stimmen nicht überein".</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td><b>Beobachtete Abweichungen:</b></td>
    <td>große Abweichungen</td>
  </tr>
  <tr>
    <td colspan="2">[ ] OK  [ ] kosmetische Abweichungen [ ] mittlere Abweichungen  [ ] große Abweichungen [ ] System unbenutzbar</td>
  </tr>
</table>


### 5.2 User-Testfälle

| TC User1: Change View       |                                                                                                                                                                                                                                                                    |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                   | View wechseln                                                                                                                                                                                                                                                      |
| Ausgangszustand:            | Der Nutzer ist ausgeloggt.                                                                                                                                                                                                                                         |
| Aktion:                     | Der User klickt auf einen der anderen Views auf dem Dashboard auf der oberen Leiste und gelangt dadurch zu einer anderen Ansicht. Für die User Rolle z.B. „Gewächshaus“ oder „Dashboard“. Für die Admin Rolle zusätzlich „Nutzer“, „Accesspoints“ oder „Audit-Log“ |
| Erwarteter Ergebniszustand: | Der View wird gewechselt und angezeigt.                                                                                                                                                                                                                            |
| Beobachtete Abweichungen:   | große Abweichungen                                                                                                                                                                                                                                                 |

| TC User2: Choose Plant       |                                                                                                                                                    |
|------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                    | Pflanze auswählen                                                                                                                                  |
| Ausgangszustand:             | Der Nutzer ist eingeloggt und es müssen bereits Pflanzen im System registriert worden sein.                                                        |
| Aktion:                      | Der Nutzer klickt auf den View Gewächshäuser und wählt eines aus. Anschließend wählt er von diesem eine Pflanze um sie auf dem Dashboard zu sehen. |
| Erwarteter Ergebniszustand:  | Die Daten zur Pflanze können eingesehen werden.                                                                                                    |
| Beobachtete Abweichungen:    | große Abweichungen                                                                                                                                 |

| TC User3:  Get All Plants From Greenhouse |                                                                                                                                             |
|-------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                                 | alle Pflanzen von Gewächshaus anzeigen                                                                                                      |
| Ausgangszustand:                          | Der Nutzer (Admin, Gärtner) ist eingeloggt und es müssen bereits Gewächshäuser mit zugewiesenen Pflanzen im System registriert worden sein. |
| Aktion:                                   | Der Nutzer klickt auf den View Gewächshäuser und wählt eines aus. Anschließend klickt er bei diesem Gewächshaus bei Pflanzen auf "Liste".   |
| Erwarteter Ergebniszustand:               | Eine Liste aller Pflanzen eines Gewächshauses werden angezeigt                                                                              |
| Beobachtete Abweichungen:                 | große Abweichungen                                                                                                                          |


### 5.3 Gärtner-Testfälle

| TC Gärtner1:  Change limit values / intervals  |                                                                                                                                  |
|--------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                                        | Grenzwerte / Intervalle ändern                                                                                                   |
| Ausgangszustand:                                 | Der Gärtner ist eingeloggt und ihm wurde mindestens ein Gewächshaus zugeteilt.                                                   |
| Aktion:                                          | Der Gärtner wechselt den View auf Pflanzen. Er wählt eine aus und klickt auf „bearbeiten“, was durch einen Stift dargestellt ist |
| Erwarteter Ergebniszustand:                      | Die Grenzwerte / Intervalle können erfolgreich geändert werden.                                                                  |
| Beobachtete Abweichungen:                        | große Abweichungen                                                                                                               |

| TC Gärtner2.1:  Add Plant   |                                                                                                                                   |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                   | Pflanze hinzufügen                                                                                                                |
| Ausgangszustand:            | Der Gärtner ist eingeloggt                                                                                                        |
| Aktion:                     | Der Gärtner klickt auf den View „Pflanzen“ und klickt auf "Pflanze hinzufügen" was in Form einer Box rechts oben dargestellt ist. |
| Erwarteter Ergebniszustand: | Die Pflanze wird hinzugefügt                                                                                                      |
| Beobachtete Abweichungen:   | große Abweichungen                                                                                                                |
   
| TC Gärtner2.2:  Edit Plant  |                                                                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                   | Pflanze bearbeiten                                                                                                                               |
| Ausgangszustand:            | Der Gärtner ist eingeloggt und es existieren zu bearbeitende Pflanzen                                                                            |
| Aktion:                     | Der Gärtner klickt auf den View „Pflanzen“ und wählt neben der zu bearbeitenden Pflanze „bearbeiten“, was in Form eines Stiftes dargestellt ist. |
| Erwarteter Ergebniszustand: | Die Daten der Pflanze werden geändert                                                                                                            |
| Beobachtete Abweichungen:   | große Abweichungen                                                                                                                               |

| TC Gärtner2.3:  Delete Plant |                                                                                                                                                |
|------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                    | Pflanze löschen                                                                                                                                |
| Ausgangszustand:             | Der Gärtner ist eingeloggt und es existieren zu löschende Pflanzen                                                                             |
| Aktion:                      | Der Gärtner klickt auf den View „Pflanzen“ und wählt neben der zu löschenden Pflanze „löschen“, was in Form eines Papierkorbs dargestellt ist. |
| Erwarteter Ergebniszustand:  | Die Pflanze wird gelöscht                                                                                                                      |
| Beobachtete Abweichungen:    | große Abweichungen                                                                                                                             |

| TC Gärtner3.1:  Add Plant To Greenhouse |                                                                                                                |
|-----------------------------------------|----------------------------------------------------------------------------------------------------------------|
| Use Case:                               | Pflanze zu Gewächshaus hinzufügen                                                                              |
| Ausgangszustand:                        | Der Gärtner ist eingeloggt und es müssen bereits Gewächshäuser und Pflanzen im System registriert worden sein. |
| Aktion:                                 |                                                                                                                |
| Erwarteter Ergebniszustand:             | Die Pflanze wird zu einem Gewächshaus hinzugefügt                                                              |
| Beobachtete Abweichungen:               | große Abweichungen                                                                                             |

| TC Gärtner3.2:  Delete Plant From Greenhouse |                                                                                                                |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| Use Case:                                    | Pflanze von Gewächshaus entfernen                                                                              |
| Ausgangszustand:                             | Der Gärtner ist eingeloggt und es müssen bereits Gewächshäuser und Pflanzen im System registriert worden sein. |
| Aktion:                                      |                                                                                                                |
| Erwarteter Ergebniszustand:                  | Die Pflanze wird von einem Gewächshaus entfernt                                                                |
| Beobachtete Abweichungen:                    | große Abweichungen                                                                                             |                                                                                                      


### 5.4 Admin-Testfälle

| TC Admin1.1:  Create User   |                                                                                                                              |
|-----------------------------|------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                   | Nutzer hinzufügen                                                                                                            |
| Ausgangszustand:            | Der Admin ist eingeloggt                                                                                                     |
| Aktion:                     | Der Admin klickt auf den View „Nutzer“ und klickt auf "Nutzer hinzufügen" was in Form einer Box rechts oben dargestellt ist. |
| Erwarteter Ergebniszustand: | Der Nutzer wird hinzugefügt                                                                                                  |
| Beobachtete Abweichungen:   | große Abweichungen                                                                                                           |

| TC Admin1.2:  Update User   |                                                                                                                                             |
|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                   | Nutzer bearbeiten                                                                                                                           |
| Ausgangszustand:            | Der Admin ist eingeloggt und es existieren zu bearbeitende Nutzer.                                                                          |
| Aktion:                     | Der Admin klickt auf den View „Nutzer“ und wählt neben dem zu bearbeitenden Nutzer „bearbeiten“, was in Form eines Stiftes dargestellt ist. |
| Erwarteter Ergebniszustand: | Die Daten des Nutzers werden geändert                                                                                                       |
| Beobachtete Abweichungen:   | große Abweichungen                                                                                                                          |

| TC Admin1.3:  Delete User   |                                                                                                                                           |
|-----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                   | Nutzer löschen                                                                                                                            |
| Ausgangszustand:            | Der Admin ist eingeloggt und es existieren zu löschende Nutzer.                                                                           |
| Aktion:                     | Der Admin klickt auf den View „Nutzer“ und wählt neben dem zu löschenden Nutzer „löschen“, was in Form eines Papierkorbs dargestellt ist. |
| Erwarteter Ergebniszustand: | Der Nutzer wird gelöscht                                                                                                                  |
| Beobachtete Abweichungen:   | große Abweichungen                                                                                                                        |

| TC Admin2.1:  Add Sensorstation  |                                                                                                                                            |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                        | Sensorstation hinzufügen                                                                                                                   |
| Ausgangszustand:                 | Der Admin ist eingeloggt                                                                                                                   |
| Aktion:                          | Der Admin klickt auf den View „Sensorstation“ und klickt auf "Sensorstation hinzufügen" was in Form einer Box rechts oben dargestellt ist. |
| Erwarteter Ergebniszustand:      | Sensorstation wird hinzugefügt                                                                                                             |
| Beobachtete Abweichungen:        | große Abweichungen                                                                                                                         |

| TC Admin2.2:  Edit Sensorstation  |                                                                                                                                                           |
|-----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                         | Sensorstation editieren                                                                                                                                   |
| Ausgangszustand:                  | Der Admin ist eingeloggt und es existieren Sensorstationen und Gärtner.                                                                                   |
| Aktion:                           | Der Admin klickt auf den View „Sensorstation“ und wählt neben der zu bearbeitenden Sensorstation „bearbeiten“, was in Form eines Stiftes dargestellt ist. |
| Erwarteter Ergebniszustand:       | Daten der Sensorstation wird geändert                                                                                                                     |
| Beobachtete Abweichungen:         | große Abweichungen                                                                                                                                        |

| TC Admin2.3:  Delete Sensorstation  |                                                                                                                                                         |
|-------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                           | Sensorstation entfernen                                                                                                                                 |
| Ausgangszustand:                    | Der Admin ist eingeloggt und es existieren Sensorstationen und Gärtner.                                                                                 |
| Aktion:                             | Der Admin klickt auf den View „Sensorstation“ und wählt neben der zu löschenden Sensorstation „löschen“, was in Form eines Papierkorbs dargestellt ist. |
| Erwarteter Ergebniszustand:         | Sensorstation wird entfernt                                                                                                                             |
| Beobachtete Abweichungen:           | große Abweichungen                                                                                                                                      |

| TC Admin2.4:  Add Greenhouse To Sensorstation |                                                                       |
|-----------------------------------------------|-----------------------------------------------------------------------|
| Use Case:                                     | Gewächshaus zuweisen                                                  |
| Ausgangszustand:                              | Der Admin ist eingeloggt und es existieren Gewächshäuser und Gärtner. |
| Aktion:                                       |                                                                       |
| Erwarteter Ergebniszustand:                   | Es wird ein Gewächshaus einer Sensorstation zugewiesen                |
| Beobachtete Abweichungen:                     | große Abweichungen                                                    |

| TC Admin2.5:  Delete Greenhouse From Sensorstation |                                                                       |
|----------------------------------------------------|-----------------------------------------------------------------------|
| Use Case:                                          | Gewächshaus zurückweisen                                              |
| Ausgangszustand:                                   | Der Admin ist eingeloggt und es existieren Gewächshäuser und Gärtner. |
| Aktion:                                            |                                                                       |
| Erwarteter Ergebniszustand:                        | Es wird ein Gewächshaus von einer Sensorstation zurückgewiesen        |
| Beobachtete Abweichungen:                          | große Abweichungen                                                    |

| TC Admin3.1:  Add Accesspoint  |                                                                                                                                         |
|--------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                      | Accesspoint hinzufügen                                                                                                                  |
| Ausgangszustand:               | Der Admin ist eingeloggt                                                                                                                |
| Aktion:                        | Der Admin klickt auf den View „Accesspoints“ und klickt auf "Accesspoint hinzufügen" was in Form einer Box rechts oben dargestellt ist. |
| Erwarteter Ergebniszustand:    | Ein Accesspoint wird hinzugefügt                                                                                                        |
| Beobachtete Abweichungen:      | große Abweichungen                                                                                                                      |

| TC Admin3.2:  Edit Accesspoint  |                                                                                                                                                                             |
|---------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                       | Accesspoint hinzufügen                                                                                                                                                      |
| Ausgangszustand:                | Der Admin ist eingeloggt und es existieren Accesspoints.                                                                                                                    |
| Aktion:                         | Der Admin klickt auf den View „Accesspoints“ und klickt neben dem zu bearbeitenden Accesspoint auf die Schaltfäche „bearbeiten“, was in Form eines Stiftes dargestellt ist. |
| Erwarteter Ergebniszustand:     | Ein Accesspoint wird bearbeitet                                                                                                                                             |
| Beobachtete Abweichungen:       | große Abweichungen                                                                                                                                                          |

| TC Admin3.3:  Delete Accesspoint  |                                                                                                                                                                           |
|-----------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                         | Accesspoint löschen                                                                                                                                                       |
| Ausgangszustand:                  | Der Admin ist eingeloggt und es existieren Accesspoints.                                                                                                                  |
| Aktion:                           | Der Admin klickt auf den View „Accesspoints“ und klickt neben dem zu löschenden Accesspoint auf die Schaltfäche „löschen“, was in Form eines Papierkorbs dargestellt ist. |
| Erwarteter Ergebniszustand:       | Ein Accesspoint wird gelöscht                                                                                                                                             |
| Beobachtete Abweichungen:         | große Abweichungen                                                                                                                                                        |

| TC Admin4.1:  Add Greenhouse   |                                                                                                                                          |
|--------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                      | Gewächshaus hinzufügen                                                                                                                   |
| Ausgangszustand:               | Der Admin ist eingeloggt                                                                                                                 |
| Aktion:                        | Der Admin klickt auf den View „Gewächshäuser“ und klickt auf "Gewächshaus hinzufügen" was in Form einer Box rechts oben dargestellt ist. |
| Erwarteter Ergebniszustand:    | Gewächshaus wird hinzugefügt                                                                                                             |
| Beobachtete Abweichungen:      | große Abweichungen                                                                                                                       |

| TC Admin4.2:  Edit Greenhouse   |                                                                                                                                                                               |
|---------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                       | Gewächshaus editieren                                                                                                                                                         |
| Ausgangszustand:                | Der Admin ist eingeloggt und es existieren Gewächshäuser und Gärtner.                                                                                                         |
| Aktion:                         | Der Admin klickt auf den View „Gewächshäuser“ und klickt neben dem zu bearbeitenden Gewächshaus auf die Schaltfläche „bearbeiten“, was in Form eines Stiftes dargestellt ist. |
| Erwarteter Ergebniszustand:     | Gewächshaus wird geändert                                                                                                                                                     |
| Beobachtete Abweichungen:       | große Abweichungen                                                                                                                                                            |

| TC Admin4.3:  Delete Greenhouse  |                                                                                                                                                                             |
|----------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                        | Gewächshaus entfernen                                                                                                                                                       |
| Ausgangszustand:                 | Der Admin ist eingeloggt und es existieren Gewächshäuser und Gärtner.                                                                                                       |
| Aktion:                          | Der Admin klickt auf den View „Gewächshäuser“ und klickt neben dem zu löschenden Gewächshaus auf die Schaltfläche „löschen“, was in Form eines Papierkorbs dargestellt ist. |
| Erwarteter Ergebniszustand:      | Gewächshaus wird entfernt                                                                                                                                                   |
| Beobachtete Abweichungen:        | große Abweichungen                                                                                                                                                          |

| TC Admin4.4:  Get Gardeners From Greenhouse |                                                                       |
|---------------------------------------------|-----------------------------------------------------------------------|
| Use Case:                                   | alle Gärtner von Gewächshaus anzeigen                                 |
| Ausgangszustand:                            | Der Admin ist eingeloggt und es existieren Gewächshäuser und Gärtner. |
| Aktion:                                     |                                                                       |
| Erwarteter Ergebniszustand:                 | Alle Gärtner vom Gewächshaus werden angezeigt                         |
| Beobachtete Abweichungen:                   | große Abweichungen                                                    |


### 5.5 Sensor-Testfälle

| TC Sensor1: Read / Send Data  |                                                                                                                                  |
|-------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                     | Einlesen und Senden von Daten                                                                                                    |
| Ausgangszustand:              | Der Sensor ist mit Strom versorgt und die messenden Geräte sind angeschlossen.Zudem muss er mit einem Accesspoint verbunden sein |
| Aktion:                       | Die Messstellen lesen in einem Intervall die Daten ein und sie werden an den Accesspoint gesendet                                |
| Erwarteter Ergebniszustand:   | Die Daten werden regelmäßig an den Accesspoint per Bluetooth übermittelt                                                         |
| Beobachtete Abweichungen:     | große Abweichungen                                                                                                               |

| TC Sensor2: Send Signal     |                                                                                                                                                                              |
|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                   | Signal abgeben                                                                                                                                                               |
| Ausgangszustand:            | Der Sensor ist mit Strom versorgt und ein oder mehrere Grenzwerte werden überschritten. Zudem ist er mit einem Accesspoint verbunden                                         |
| Aktion:                     | Ein oder mehrere Grenzwerte werden überschritten und diese durch den Accesspoint mitgeteilt. Der Sensor gibt ein eindeutig identifizierbares Ton- oder Lichtsignal von sich. |
| Erwarteter Ergebniszustand: | Ein oder mehrere Ton oder Lichtsignale erfolgen.                                                                                                                             |
| Beobachtete Abweichungen:   | große Abweichungen                                                                                                                                                           |

| TC Sensor3: Coupling with Accesspoint|                                                                                                                                             |
|--------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                            | Kopplen mit Accesspoint                                                                                                                     |
| Ausgangszustand:                     | Der Sensor ist mit Strom versorgt.                                                                                                          |
| Aktion:                              | Ein Schalter am Sensor wird betätigt und das Koppeln wird eingeleitet. Der erste Accesspoint der sich mit dem Sensor koppelt wird verbunden |
| Erwarteter Ergebniszustand:          | Der Sensor und ist mit einem validen Accesspoint in unter 5 Minuten verbunden                                                               |
| Beobachtete Abweichungen:            | große Abweichungen                                                                                                                          |


### 5.6 Accesspoint-Testfälle

| TC Accesspoint1: Coupling with Sensor |                                                                                                                                      |
|---------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                             | Koppeln mit Sensor                                                                                                                   |
| Ausgangszustand:                      | Der Sensor ist eingeschaltet und befindet sich im Kopplungsmodus. Der Accesspoint ist eingeschaltet und mit dem Webserver verbunden. |
| Aktion:                               | Die Sensor Station wird in den Kopplungs Modus gebracht. Ein Admin leitet über die Weboberfläche das Koppeln mit dem Sensor ein      |
| Erwarteter Ergebniszustand:           | Der Sensor ist mit dem Accesspoint verbunden                                                                                         |
| Beobachtete Abweichungen:             | große Abweichungen                                                                                                                   |

| TC Accesspoint2: Sensor data processing |                                                                                                                                                                                          |
|-----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Use Case:                               | Sensor Daten verarbeiten                                                                                                                                                                 |
| Ausgangszustand:                        | Der Accesspoint ist mit dem Sensor verbunden und eingeschaltet. Ausserdem muss er mit dem Webserver verbunden sein.                                                                      |
| Aktion:                                 | Der Sensor schickt die Messdaten an den Accesspoint. Die Daten werden an den Webserver weitergeleitet. Wenn Grenzwerte überschritten werden wird ein Signal an den Sensor weitergeleitet |
| Erwarteter Ergebniszustand:             | Die Daten werden an den Webserver weitergeleitet. Im Fall von Grenzwert Überschreitung der Sensor wird signalisiert. Nach erfolgreicher übermittlung werden die Daten gelöscht           |
| Beobachtete Abweichungen:               | große Abweichungen                                                                                                                                                                       |



> Bewerten Sie das vom Entwicklungsteam zur Verfügung gestellte Testdrehbuch (=Liste der Testfälle) in Hinblick auf Testüberdeckung und Wiederverwendbarkeit.

# 6. Weiter Auffälligkeiten
> Führen Sie hier weiter Auffälligkeiten an bzw. geben Sie konkrete Verbesserungsvorschläge.

# 7. Tabellarische Aufstellung festgestellter Mängel
> Ergänzen Sie hier eine kurze tabellarische Aufstellung aller festgestellten Mängel (inkl. KLassifizierung).