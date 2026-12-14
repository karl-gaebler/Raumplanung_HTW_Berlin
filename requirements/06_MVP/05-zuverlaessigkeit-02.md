# 5. Zuverlässigkeit (Reliability)

## Anforderung
Alle Änderungen an Raumbelegung und Reservierungsstatus müssen dauerhaft protokolliert werden und inhaltlich nachvollziehbar bleiben.

## Beschreibung
Für Reservierung, Stornierung und Ablehnung werden mindestens Zeitstempel, Benutzer-ID, Raum-ID, Vorgang und Ergebnis gespeichert. Bei einem Fehler darf ein Vorgang nicht halb ausgeführt bleiben: Entweder wird die Reservierung vollständig bestätigt oder vollständig zurückgenommen. Dies ermöglicht die Datenprüfung nach Störungen und verhindert langfristig unklare oder verlorene Buchungszustände.
