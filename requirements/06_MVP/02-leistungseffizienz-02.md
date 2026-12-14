# 2. Leistungseffizienz (Performance Efficiency)

## Anforderung
Die gleichzeitige Reservierung desselben Raums darf niemals zu mehr als einer bestätigten Buchung für denselben Zeitraum führen.

## Beschreibung
Egal wieviel Nutzende gleichzeitig versuchen eine Buchung für denselben Raum und Zeitraum zu tätigen, es erhält höchstens eine Person eine Bestätigung; alle anderen erhalten einen eindeutigen Status, dass die Buchung nicht erfolgreich war. Dadurch bleibt die Datenbank auch bei hoher Nutzung konsistent und eindeutig.
