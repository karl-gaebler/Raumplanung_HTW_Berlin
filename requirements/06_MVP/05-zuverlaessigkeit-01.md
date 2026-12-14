# 5. Zuverlässigkeit (Reliability)

## Anforderung
Bestätigte Reservierungen dürfen bei Neustarts, Netzwerkabbrüchen oder wiederholten Übermittlungen weder verloren gehen noch doppelt angelegt werden.

## Beschreibung
Der Server muss jede Buchungsanfrage anhand einer dauerhaften, vom Nutzer oder Client erzeugten Anfrage-ID verarbeiten. Eine wiederholte Anfrage mit derselben ID gibt dasselbe Reservierungsergebnis zurück und erzeugt keinen neuen Datensatz. Nach einem Neustart müssen alle bestätigten Reservierungen aus dem dauerhaften Speicher verfügbar sein.
