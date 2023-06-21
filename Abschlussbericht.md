# 1. Analyse des Projektablaufs
**Vergleich der geplanten Meilensteine mit dem tatsächlichen Verlauf des Projektes.
Analyse der geleisteten Stunden (Anteil der jeweiligen Entwurfsaktivitäten an der Gesamtzahl der Stunden)**

### Backend
Mit den Issues im Backend waren wir dem Zeitplan ziemlich von Anfang an immer etwas hinterher, da wir es zu Beginn nicht schafften parallel zu arbeiten. Sobald das Grundgerüst aufgesetzt war, konnten wir aber stetigen Fortschritt vorweisen. 

Das extremste Beispiel dafür, dass unsere Issues nicht immer zur geplanten Zeit fertig wurden, ist wahrscheinlich das Issue "Basic implementation for logging", welches für den zweiten Sprint angesetzt war, also am 23.03. hätte fertig sein sollen. Dieses war allerdings erst mit 15.05. abgeschlossen. Das Logging nahm einen Großteil der Zeit ein, die Person, die hauptsächlich damit beschäftigt war, verbrachte ein ganzes Drittel der geleisteten Stunden damit.

Des Weiteren im Vergleich zur ersten Timeline wurde in den zwei letzten Sprints nicht ausschließlich getestet, sondern auch einige "mitgeschleppte" Issues und Bugs nahmen auch dort noch viel Platz ein. Häufig wurden Issues um eine Deadline verschoben, selten um zwei. 

Zur ersten größeren Deadline am 19.05. waren jedoch alle zentralen Funktionen implementiert, somit gab es zwar während des Prozesses einige Verspätungen, das Projektziel konnte aber dennoch zum festgelegten Zeitpunkt erreicht werden.

### Frontend

Im Frontendpart wurden die Issues meistens innerhalb der geplanten Sprints fertiggestellt, allerdings haben sie sehr oft mehr Zeit eingenommen als zu Beginn geschätzt wurde. Besonders das Erstellen der Wireframes in den ersten 3 Sprints hat viel länger gedauert als beabsichtigt. 

Der größte Teil der Frontendstruktur wurde in den Sprints 1-4 implementiert, dafür wurden etwa 160 Stunden aufgewendet. In den Sprints 5-7 wurden sämtliche Tabellenfunktionen implementiert sowie die Migration zum Live API fand statt. Außerdem wurden während diesem Prozess noch viele Bugs gefunden (einige auch im Zuge des Abnahmetests) und gefixt. 

### Raspberry Pi

Das größte Problem beim Raspberry Pi war es sich in die ganze Documentation einzulesen von Bleak und aiohttp und asyncio. Ich habe zum ersten mal mit dem Konzept von asynchronous programming gearbeitet und musste deshalb noch einiges lernen. Auch die Verwendung von Git war etwas das ich lernen musste.

Von der Zeiteinteilung wurde zuerst der Bluetooth-Teil zuerst erarbeitet in enger Zusammenarbeit mit dem Arduino. Hierfür wurde auch die Datenbank implementiert was ohne große Hindernisse funktioniert hat. Hierfür wurde auch ein Mock-Rest Server erstellt um die Rest-Calls auch gleich auszuprobieren welcher aber im Laufe der Entwicklungen nicht mehr erweitert und Vervollständigt wurde da dass Backend und Frontend lauffähig waren.

Anschließend wurde die Async-Structure aufgebaut und die einzelnen Teile zusammengefügt. Hierbei schlichen sich noch ein zwei Fehler ein welche aber nicht all zu schwer waren und diese konnten auch noch entfernt wurden. 
Zum Schluss wurde das logging Implementiert welches in einer eigenen Logfile gespeichert wird und alle paar Minuten an das Backend geschickt wird und zusätzlich persistent gespeichert.

Der größte Knackpunkt war wahrscheinlich die Bluetooth Version des Raspberry welcher zu einigen komischen Side-Effekten geführt hat wie Verbindungsfehlschlägen etc. Dies wurde durch ein Upgrade aber behoben.

### Arduino

Der Großteil der Arduino-Entwicklung geschah in den Sprints 3-5, mit ein paar
Bugfixes in Sprint 6. Funktionstechnisch funktionierte bis dahin fast alles, nur
Signaltöne am Lautsprecher wurden erst in Sprint 7 implementiert.

Softwareseitig verlief die Entwicklung größtenteils problemlos, bis auf ein paar
Tücken mit der ArduinoBLE-Library und einem Update für PlatformIO nach dem nur
mehr nicht funktionstüchtiger Code generiert wurde. Zum Testen der
BLE-Schnittstelle kam nRF-Connect am Smartphone zum Einsatz, welches in der
Bedienung zwar etwas unhandlich, ansonsten aber sehr hilfreich.war.

Hardwareseitig funktionierten der Arduino, LED, Dipswitch, Lautsprecher sowie
die meisten Sensoren anstandslos. Der Lichtsensor jedoch bereitete lange Zeit
Kopfschmerzen - uns wurde nicht einmal die gesamte Hardware zur korrekten
Beschaltung dessen zur Verfügung gestellt, geschweige denn eine Möglichkeit zur
Kalibrierung. Ein Lichtwiderstand wäre hier eine weitaus bessere Wahl als
ein Fototransistor. Außerdem war das Kabel für den Luftsensor 1. falsch
verdrahtet (Drahtfarben) und 2. nicht für den Gebrauch mit einem Breadboard
ausgelegt.

Neu war für mich in diesem Projekt vor allem die Arbeit mit PlatformIO und einem
mehrere Dateien umfassenden Arduino/C++-Projekt, sowie die Verwendung von
Bluetooth LE und jeglichen der von uns benützten Sensoren.

# 2. Analyse des implementierten Systems

**War das initiale Konzept (incl. Use Cases, fachliches Klassendiagramm) während der gesamten Entwicklung stabil? Wenn nein, welche Teile haben sich geändert?**

Die zu Beginn entwickelten Use-Cases waren sehr gut ausgearbeitet, sind bis zum Ende hin großteils unverändert geblieben und waren eine große Hilfe bei der Implementation selbst. Beim Klassendiagramm war das anders. Gerade auch wieder mit dem Logging war zu Beginn nicht klar, welches Framework verwendet werden würde und wie viele bzw. welche Klassen benötigt werden würden. Zusätzlich wurden die identifizierenden Felder einiger Entitäten immer wieder entweder im Datentyp oder in der Bezeichnung abgeändert. Bei Enumerationen, zum Beispiel `AccessPointStatus`, wurden die Kategorien verändert. Das Foto als eigene Klasse wurde erst später mit der Implementation des Up- und Downloads eingeführt.

**War die in der SW-Architektur geplante Komponentenstruktur während der Implementierung stabil? Wenn nein, welche Teile haben sich geändert?**

Die Komponentenstruktur hat sich ebenfalls während des Projekts verändert: `AuditLogEntry` wurde zu `LoggingEventJson`, `LogEntity` zu `LoggingEvent`. Hinzu kamen `LoggingEventException`, `LoggingEventProperty` (wegen dem Logging Framework logback), `PhotoData` und `PostAccessPointResponse`. Bei der Ebene der Controller kamen `FrontendController` und `VisitorController` hinzu. Auf der View-Ebene...

**Konnte die gesamte geplante Funktionalität des Systems realisiert werden?**

Die gesamte geplante Funktionalität des Systems konnte implementiert werden.

**Welche Erfahrungen konnten Sie mit dem Qualitätsmanagement Ihres Systems sammeln?**

Bezüglich des Qualitätmanagements wurden einige Funktionalitäten bereits früh mittels Unit-Tests kontrolliert werden, allerdings wäre es sicher sinnvoll gewesen, früher und rigoroser in dieser Hinsicht zu testen. Besonders das Tool SonarQube hätten wir noch etwas mehr während der laufenden Implementation in Anspruch nehmen können, aber es hat auch so gut funktioniert. 

Viele Probleme konnten bereits früh durch unser Merge-Verhalten mit Git erkannt werden. Jede Änderung musste einen Merge Request durchlaufen, welcher oft einiges an Diskussion und Änderungsvorschlägen nach sich zog. Erst nach Bestätigung mindestens eines anderen Teammitglieds wurde auch gemerged.

# 3. Ursachenanalyse

**Falls unter den ersten beiden Punkten eklatante Diskrepanzen und Probleme festgestellt wurden, worin können die Ursachen gelegen haben? Was könnte Ihr Team beim nächsten Mal besser machen?**

Beim Klassendiagramm hätten wir etwas sorgfältiger in der Planung sein können, um uns einige Änderungen mit Bezeichnungen sowie Datentypen zu ersparen. In einigen Fällen haben wir erst spät im Laufe der Implementation gemerkt, dass durch ein anderer Datentyp besser geeignet ist, was teilweise Änderungen in mehreren Codeteilen mit sich zog. Außerdem hätten wir früher mit ausführlichen Unit-Tests beginnen können, diese haben wir zum Zeitpunkt der Erstimplementation größtenteils vernachlässigt.

# 4. Erfahrungen mit den eingesetzten Werkzeugen

**Boten die verwendeten Werkzeuge adäquate Unterstützung bei der Entwicklung? Mit welchen Werkzeugen hatten Sie Probleme? Welche haben gut funktioniert?**

## Frontend

Das Frontend wurde mit **React** und **TypeScript** implementiert und mit UI Komponenten von Material UI. Wir haben **vite** benutzt um das Frontend zu builden und **vitest** für Testing. Wir hatten schon vor dem Projekt Erfahrung mit diesen Tools und sie haben gut funktioniert.

## Raspberry Pi

Bei der Implementierung des Raspberrys wurde großteils mit 4 Werkzeugen gearbeitet.

**sqlite3**: Bei sqlite war die Dokumentation eigentlich ganz gut und es tauchten nicht wirklich große Fragen, auf welche nicht durch eine kurze Google-Suche beantwortet wurden.

**asyncio**: Die asyncio Dokumentation war ein wenig schwieriger. Es war manchmal nicht ganz so einfach Lösungen für gesuchte Probleme zu finden und darum wurde hier eigentlich auch viel Zeit investiert.

**bleak**: Hier gilt eigentlich das gleiche wie für die asyncio Dokumentation. Zusätzlich war hier halt noch das Problem mit der Bluetooth-Version welche für einige Probleme sorgte, welche schon vor dem Upgrade probiert wurden, auszubessern, aber dann mit dem Upgrade verschwunden sind.

**aiohttp**: Die aiohttp Dokumentation war, meinem Erachten nach, ein wenig besser als jene von asyncio. Hierbei gab es nicht wirklich Probleme, da es quasi asyncio in REST war und somit das Einlesen um einiges einfacher wurde.


# 5. Feedback zur Proseminar-Organisation

**Fanden Sie die Art der Durchführung des Projekts sinnvoll? Haben Sie Verbesserungsvorschläge?**

Die Durchführung eines solchen Projektes fanden wir definitiv sinnvoll, besonders da wir erstmals Erfahrungen im längeren Arbeiten als Team und das Zusammenspiel mehrerer Codeteile sammeln konnten. Ein Verbesserungsvorschlag wäre, dass es zu Beginn des Projekts etwas mehr Material bzgl. üblicherweise verwendeten Frameworks u.ä. geben könnte, sodass man weniger Zeit mit der Recherche verbringen muss und sich mehr um das eigentlich Implementieren kümmern kann.

Die Aufforderung, dass jedes Teammitglied eine Zeitaufzeichnung führen sollte, fanden wir auch sehr gut, so bekam man ein Gefühl dafür, wie lang man den ungefähr wofür schlussendlich tatsächlich gebraucht hat. Außerdem sieht die PS-Leitung so sehr gut, wie viel Aufwand das Projekt letztendlich war, da in vielen anderen Proseminaren der tatsächliche Zeitaufwand seitens der Student*innen definitiv unterschätzt wird.
