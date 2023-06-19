# 1. Analyse des Projektablaufs
_Vergleich der geplanten Meilensteine mit dem tatsächlichen Verlauf des Projektes.
Analyse der geleisteten Stunden (Anteil der jeweiligen Entwurfsaktivitäten an der Gesamtzahl der Stunden)_

## Backend
Dass Issues zur geplanten Zeit fertig wurden, war eher die Ausnahme. Das extremste Beispiel dafür ist wahrscheinlich das Issue "Basic implementation for logging", welches für den zweiten Sprint angesetzt war, also am 23.03. hätte fertig sein sollen, allerdings erst mit 15.05. abgeschlossen war. In den zwei letzten Sprints wurde zwar auch getestet, allerdings nahmen viele "mitgeschleppte" Issues auch dort noch viel Platz ein. Häufig wurden Issues um eine Deadline verschoben, selten um zwei. Zur ersten größeren Deadline am 19.05. waren jedoch alle zentralen Funktionen implementiert, somit gab es zwar während des Prozesses einige Verspätung, das Projektziel konnte aber dennoch zum festgelegten Zeitpunkt erreicht werden. Wie bereits erwähnt nahm das Logging einen Großteil der Zeit ein, die Person, die hauptsächlich damit beschäftigt war, verbrachte ein ganzes Drittel der geleisteten Stunden damit.

## Frontend

Im Frontendpart wurden die Issues meistens innerhalb der geplanten Sprints fertiggestellt, allerdings haben sie sehr oft mehr Zeit eingenommen als zu Beginn geschätzt wurde. Besonders das Erstellen der Wireframes in den ersten 3 Sprints hat viel länger gedauert als beabsichtigt. 

Der größte Teil der Frontendstruktur wurde in den Sprints 1-4 implementiert, dafür wurden etwa 160 Stunden aufgewendet. In den Sprints 5-7 wurden sämtliche Tabellenfunktionen implementiert sowie die Migration zum Live API fand statt. Außerdem wurden während diesem Prozess noch viele Bugs gefunden (einige auch im Zuge des Abnahmetests) und gefixt. 

## Arduino und Raspi


# 2. Analyse des implementierten Systems

_War das initiale Konzept (incl. Use Cases, fachliches Klassendiagramm) während der gesamten Entwicklung stabil? Wenn nein, welche Teile haben sich geändert?_

Die zu Beginn entwickelten Use-Cases waren sehr gut ausgearbeitet, sind bis zum Ende hin großteils unverändert geblieben und waren eine große Hilfe bei der Implementation selbst. Beim Klassendiagramm war das anders. Gerade auch wieder mit dem Logging war zu Beginn nicht klar, welches Framework verwendet werden würde und wie viele bzw. welche Klassen benötigt werden würden. Zusätzlich wurden die identifizierenden Felder einiger Entitäten immer wieder entweder im Datentyp oder in der Bezeichnung abgeändert. Bei Enumerationen, zum Beispiel `AccessPointStatus`, wurden die Kategorien verändert. Das Foto als eigene Klasse wurde erst später mit der Implementation des Up- und Downloads eingeführt.

_War die in der SW-Architektur geplante Komponentenstruktur während der Implementierung stabil? Wenn nein, welche Teile haben sich geändert?_

Die Komponentenstruktur hat sich ebenfalls während des Projekts verändert: `AuditLogEntry` wurde zu `LoggingEventJson`, `LogEntity` zu `LoggingEvent`. Hinzu kamen `LoggingEventException`, `LoggingEventProperty` (wegen dem Logging Framework logback), `PhotoData` und `PostAccessPointResponse`. Bei der Ebene der Controller kamen `FrontendController` und `VisitorController` hinzu. Auf der View-Ebene...

_Konnte die gesamte geplante Funktionalität des Systems realisiert werden?_

Die gesamte geplante Funktionalität des Systems konnte implementiert werden.

_Welche Erfahrungen konnten Sie mit dem Qualitätsmanagement Ihres Systems sammeln?_

Bezüglich des Qualitätmanagements wurden einige Funktionalitäten bereits früh mittels Unit-Tests kontrolliert werden, allerdings wäre es sicher sinnvoll gewesen, früher und rigoroser in dieser Hinsicht zu testen. Besonders das Tool SonarQube hätten wir noch etwas mehr während der laufenden Implementation in Anspruch nehmen können, aber es hat auch so gut funktioniert. 

Viele Probleme konnten bereits früh durch unser Merge-Verhalten mit Git erkannt werden. Jede Änderung musste einen Merge Request durchlaufen, welcher oft einiges an Diskussion und Änderungsvorschlägen nach sich zog. Erst nach Bestätigung mindestens eines anderen Teammitglieds wurde auch gemerged.

# 3. Ursachenanalyse
> - Falls unter den ersten beiden Punkten eklatante Diskrepanzen und Probleme festgestellt wurden, worin können die Ursachen gelegen haben?
> - Was könnte Ihr Team beim nächsten Mal besser machen?

# 4. Erfahrungen mit den eingesetzten Werkzeugen
> - Beschreiben Sie zumindest folgende Aspekte:
> - Boten die verwendeten Werkzeuge adäquate Unterstützung bei der Entwicklung?
> - Mit welchen Werkzeugen hatten Sie Probleme? Welche haben gut funktioniert?

# 5. Feedback zur Proseminar-Organisation
> - Fanden Sie die Art der Druchführung des Projekts sinnvoll?
> - Haben Sie Verbesserungsvorschläge?