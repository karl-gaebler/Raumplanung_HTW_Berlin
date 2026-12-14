# 4. Interaktionsfähigkeit (Interaction Capability)

## Anforderung
Fehler-, Konflikt- und Erfolgszustände einer Reservierung müssen verständlich benannt und mit einer konkreten nächsten Handlung versehen werden.

## Beschreibung
**Konkretes Beispiel für einen Konflikt:** Lukas wählt Raum C 217 am Dienstag, 21. April 2026, von 14:00 bis 16:00 Uhr, kurz bevor eine andere Person denselben Raum bestätigt. Das System zeigt:

> „Raum C 217 ist für 14:00–16:00 Uhr nicht mehr verfügbar. Bitte wählen Sie einen anderen freien Raum oder ändern Sie die Uhrzeit.“

Zusätzlich werden weiterhin freie Alternativen eingeblendet, zum Beispiel C 218 von 14:00 bis 16:00 Uhr oder C 217 von 16:00 bis 18:00 Uhr.

Bei Erfolg zeigt die Anwendung den Status „Bestätigt“, die Reservierungs-ID, Raum C 217, Datum und Uhrzeit sowie die Schaltflächen „Stornieren“ und „In Kalender speichern“. Bei einer Stornierung fordert das System eine eindeutige Rückfrage und setzt danach den Status „Storniert“; der Zeitraum wird unmittelbar wieder als verfügbar angezeigt. Bei Netzwerkfehlern lautet der Status „Nicht bestätigt“ statt „Bestätigt“, sodass kein Nutzer fälschlich von einer erfolgreichen Buchung ausgeht.
