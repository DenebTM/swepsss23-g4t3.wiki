<sub><b>Hinweis:</b> Dieses Dokument wird auf Basis des Testprotokolls (=ausgefüllte Version der Liste der Testfälle) erstellt.</sub>

# 1. Ergebnis
> Fassen Sie das Ergebnis Ihres Systemtests zusammen - wann wurde der Test mit wie vielen Testfällen durchgeführt, wie viele Fehler wurden in welcher Kritikalität gefunden?

# 2. Funktionalität
_Welche Überdeckung weisen Ihre Testfälle auf? Setzen Sie dazu Ihre Testfälle mit den Use Cases in Beziehung._

Unsere Testfälle decken sich ziemlich identisch mit den Use cases, in den Testcases wurden diese sogar noch etwas genauer dargelegt. Dadurch konnten wir eine sehr hohe Testabdeckung mit unseren Testcases erzielen.

_Sind Schnittstellen zu anderen Systemen mit Testfällen abgedeckt? Ergebnis?_

Natürlich wurden auch die Schnittstellen zum Arduino und zum Raspberry entsprechend getestet. In den Testcases findet man sowohl Tests zum Verbindungsaufbau, als auch zum Datentransfer zum Backend sowie Detektion von defekten Sensoren oder Werte außerhalb der Norm. Bei unseren Systemtests hat das gesamte System wie erwartet funktioniert.

# 3. Performanz, Fehlertoleranz und Stabilität
> Prüfen Sie zumindest folgende Aspekte:
> - Ist das Antwortverhalten des Systems im vereinbarten Rahmen?
> - Reagiert das System in angemessener Weise auf Fehlerzustände (z.B. Neustart des Accesspoints, kurzfristiger Ausfall der Kommunikation zwischen Minirechner und zentralem Backend (etc.)?
> - Reagiert Ihr System stabil auf fehlerhafte und attackierende Eingaben?
> - Ist sichergestellt, dass gelöschte/inaktive Benutzeraccounts, Access Points und Sensorstationen keine Auswirkungen auf vergangene Berichtszeiträume haben?

# 4. Usability
> Wird das Gesamtkonzept des Systems den Bedürfnissen der adressierten Zielgruppe gerecht?

# 5. Weiter Auffälligkeiten
> Führen Sie hier weiter Auffälligkeiten und noch zu leistende Arbeiten an.