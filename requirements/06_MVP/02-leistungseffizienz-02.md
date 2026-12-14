# 2. Leistungseffizienz (Performance Efficiency)

## Anforderung
Die gleichzeitige Reservierung desselben Raums darf niemals zu mehr als einer bestätigten Buchung für denselben Zeitraum führen.

## Beschreibung
Das System muss die Verfügbarkeitsprüfung und das Anlegen der Reservierung als atomare Datenoperation ausführen. Unter 100 gleichzeitigen Buchungsversuchen für denselben Raum und Zeitraum erhält höchstens ein Nutzer eine Bestätigung; alle anderen erhalten einen eindeutigen Konfliktstatus. Dadurch bleibt die Datenbank auch bei hoher Nutzung konsistent.
