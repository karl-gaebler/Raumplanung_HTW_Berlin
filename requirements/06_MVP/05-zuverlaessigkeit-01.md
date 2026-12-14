# 5. Zuverlässigkeit (Reliability)

## Anforderung
Bestätigte Reservierungen dürfen bei Neustarts, Netzwerkabbrüchen oder wiederholten Übermittlungen weder verloren gehen noch doppelt angelegt werden.

## Beschreibung
Der Server muss jede Buchungsanfrage anhand einer dauerhaften und eindeutigen Anfrage-ID definieren und verarbeiten. Eine wiederholte Anfrage mit derselben ID gibt dasselbe Reservierungsergebnis zurück. Zudem müssen nach einem Neustart alle bestätigten Reservierungen aus dem dauerhaften Speicher verfügbar sein.
