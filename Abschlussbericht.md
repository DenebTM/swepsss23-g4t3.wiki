# 1. Analyse des Projektablaufs

## Backend
Dass Issues zur geplanten Zeit fertig wurden, war eher die Ausnahme. Das extremste Beispiel dafür ist wahrscheinlich das Issue "Basic implementation for logging", welches für den zweiten Sprint angesetzt war, also am 23.03. hätte fertig sein sollen, allerdings erst mit 15.05. abgeschlossen war. In den zwei letzten Sprints wurde zwar auch getestet, allerdings nahmen viele "mitgeschleppte" Issues auch dort noch viel Platz ein. Häufig wurden Issues um eine Deadline verschoben, selten um zwei. Zur ersten größeren Deadline am 19.05. waren jedoch alle zentralen Funktionen implementiert, somit gab es zwar während des Prozesses einige Verspätung, das Projektziel konnte aber dennoch zum festgelegten Zeitpunkt erreicht werden. Wie bereits erwähnt nahm das Logging einen Großteil der Zeit ein, die Person, die hauptsächlich damit beschäftigt war, verbrachte ein ganzes Drittel der geleisteten Stunden damit.

## Frontend

[to translate into German] Frontend issues were mostly completed in the planned sprints, but often took significantly more time than initially estimated. In particular, the initial wireframes and design during sprints 1-3 took a lot more time than initially estimated. Most of the frontend structure was implemented during sprints 1-4 (~160 hours), then sprints 5-7 were spent implementing the frontend table functionality, migrating o the live API, and fixing bugs which were discovered during testing.

> - Vergleich der geplanten Meilensteine mit dem tatsächlichen Verlauf des Projektes.
> - Analyse der geleisteten Stunden (Anteil der jeweiligen Entwurfsaktivitäten an der Gesamtzahl der Stunden)

# 2. Analyse des implementierten Systems
Die zu Beginn entwickelten Use-Cases waren tatsächlich stabil, anders das Klassendiagramm. Gerade auch wieder mit dem Logging war zu Beginn nicht klar, welches Framework verwendet werden würde und wie viele bzw. welche Klassen benötigt werden würden. Zusätzlich wurden die identifizierenden Felder einiger Entitäten immer wieder entweder im Datentyp oder in der Bezeichnung abgeändert. Bei Enumerationen, zum Beispiel `AccessPointStatus`, wurden die Kategorien verändert. Das Foto als eigene Klasse wurde erst später mit der Implementation des Up- und Downloads eingeführt.

Die Komponentenstruktur hat sich ebenfalls während des Projekts verändert: `AuditLogEntry` wurde zu `LoggingEventJson`, `LogEntity` zu `LoggingEvent`. Hinzu kamen `LoggingEventException`, `LoggingEventProperty` (wegen dem Logging Framework logback), `PhotoData` und `PostAccessPointResponse`. Bei der Ebene der Controller kamen `FrontendController` und `VisitorController` hinzu. Auf der View-Ebene...

Die gesamte geplante Funktionalität des Systems konnte implementiert werden.

Bezüglich des Qualitätmanagements wurden einige Funktionalitäten bereits früh mittels Unit-Tests kontrolliert werden, allerdings wäre es sicher sinnvoll gewesen, früher und rigoroser in dieser Hinsicht zu testen. Allerdings konnte viele Probleme bereits früh dadurch erkannt werden, dass jede Änderung einen Merge Request, oft auch mit einiger Diskussion und Änderungsvorschlägen, nach sich zog. Erst nach Bestätigung mindestens eines Teammitglieds wurde auch gemerged.

> - War das initiale Konzept (incl. Use Cases, fachliches Klassendiagramm) während der gesamten Entwicklung stabil? Wenn nein, welche Teile haben sich geändert?
> - War die in der SW-Architektur geplante Komponentenstruktur während der Implementierung stabil? Wenn nein, welche Teile haben sich geändert?
> - Konnte die gesamte geplante Funktionalität des Systems realisiert werden?
> - Welche Erfahrungen konnten Sie mit dem Qualitätsmanagement Ihres Systems sammeln?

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