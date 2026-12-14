# Kapitel 6 – Informationssicherheit: Nachvollziehbarkeit und Widerstandsfähigkeit

## Ziel und Relevanz

Änderungen an Reservierungen müssen bei Rückfragen nachvollziehbar sein. Der MVP soll außerdem auch bei fehlerhaften Eingaben oder nicht verfügbaren abhängigen Diensten sicher reagieren, statt unbemerkt falsche Zustände zu erzeugen.

## Anforderungen

### SEC-04 – Nichtabstreitbarkeit relevanter Aktionen

**Anforderung:** Der MVP muss das Erstellen, Ändern und Stornieren einer Reservierung mit der angemeldeten Nutzeridentität und dem Zeitpunkt der Aktion protokollieren, sodass die protokollierte Zuordnung nachträglich nicht durch einen normalen Nutzer geändert oder gelöscht werden kann.

- **Relevanz:** Bei strittigen Reservierungen muss erkennbar sein, welches Konto die Aktion ausgelöst hat. Dies ist eine technische Nachvollziehbarkeit und keine Aussage über eine rechtliche Beweiskraft.
- **Identifizierbarkeit:** Gilt für erfolgreiche Aktionen zum Erstellen, Ändern und Stornieren einer Reservierung.
- **Überprüfbarkeit:** Die genannten Aktionen werden mit Testkonten ausgeführt und die Protokolleinträge geprüft. Die Anforderung ist erfüllt, wenn jeder Eintrag die richtige Nutzeridentität und einen Zeitstempel enthält und ein normaler Nutzer den Eintrag nicht ändern oder löschen kann.

### SEC-05 – Verantwortlichkeit und Änderungshistorie

**Anforderung:** Für jede Änderung an einer Reservierung muss der MVP den vorherigen und den neuen Zustand, die ausführende Nutzeridentität und den Zeitpunkt in einer für berechtigte Administratoren einsehbaren Änderungshistorie festhalten.

- **Relevanz:** Eine Historie ermöglicht es, Änderungen bei Rückfragen oder Prüfungen zu rekonstruieren, statt nur den aktuellen Zustand zu kennen.
- **Identifizierbarkeit:** Gilt für Erstellen, Ändern und Stornieren einer Reservierung; der vorherige Zustand ist bei einer neu erstellten Reservierung „nicht vorhanden“.
- **Überprüfbarkeit:** Für jede Änderungsart wird eine Aktion mit einem Testkonto ausgeführt und anschließend die Historie mit einem berechtigten Administratorkonto geprüft. Die Anforderung ist erfüllt, wenn Akteur, Zeitpunkt sowie vorheriger und neuer Zustand korrekt enthalten sind und ein nicht berechtigtes Konto die Historie nicht einsehen kann.

### SEC-06 – Widerstandsfähigkeit bei Fehlern und ungültigen Eingaben

**Anforderung:** Der MVP muss ungültige Eingaben und den Ausfall eines für die Reservierung erforderlichen Dienstes erkennbar behandeln und darf in diesen Fällen keine unbestätigte Änderung als erfolgreiche Reservierung ausgeben.

- **Relevanz:** Ein öffentlich oder hochschulweit genutztes Reservierungssystem muss Fehlzustände sicher handhaben, damit Nutzer nicht auf falsche Belegungsinformationen vertrauen.
- **Identifizierbarkeit:** Gilt für Eingaben zu Raum und Reservierungszeitraum sowie für die im Betriebsentwurf als erforderlich gekennzeichneten Dienste, insbesondere die Speicherung von Reservierungen.
- **Überprüfbarkeit:** Es werden ungültige Raum- und Zeitangaben sowie ein Ausfall eines erforderlichen Dienstes simuliert. Die Anforderung ist erfüllt, wenn der MVP den Fehler erkennbar meldet, keine Reservierung als erfolgreich bestätigt, sofern sie nicht gespeichert wurde, und nach Wiederherstellung des Dienstes weiterhin konsistente Reservierungsdaten anzeigt.
