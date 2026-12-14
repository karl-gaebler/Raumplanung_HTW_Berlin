# 5. Zuverlässigkeit (Reliability)

## Anforderung
Alle Änderungen an Raumbelegungen und am Status der Belegung müssen dauerhaft protokolliert und gespeichert werden. werden und inhaltlich nachvollziehbar bleiben.

## Beschreibung
Für Reservierung, Stornierung und Ablehnung müssen Daten wie Zeitstempel, Benutzer-ID, Raum-ID, Vorgang-Nr und Ergebnis gespeichert werden. Bei einem Fehler darf ein Vorgang nicht halb ausgeführt bleiben: Entweder wird die Reservierung vollständig bestätigt oder vollständig zurückgenommen bzw. abgebrochen. Dies ermöglicht die Datenprüfung nach Störungen und verhindert langfristig unklar definierte oder verlorene Buchungszustände.
