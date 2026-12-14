# Kapitel 3 – Kompatibilität: Interoperabilität (ISO/IEC 25010:2023)

## Ziel und Relevanz

Interoperabilität bedeutet, dass ein Produkt Informationen mit anderen Produkten austauschen und die empfangenen Informationen für seine Funktionen nutzen kann. Das kann für die HTW-Raumplanung relevant werden, wenn Raumstammdaten oder planmäßige Belegungen aus einem von der HTW freigegebenen Nachbarsystem übernommen werden sollen. Die folgenden Beispiele beschreiben mögliche Anbindungen, nicht automatisch den Umfang des MVP.

## Anforderungen

### INT-01 – Austausch von Raumplanungsdaten

**Anforderung:** Für jede freigegebene Verbindung mit einem Nachbarsystem muss die Raumreservierung die vereinbarten Informationen gemäß einer dokumentierten Schnittstelle senden oder empfangen können.

- **Relevanz:** Die Raumplanung benötigt verlässliche Raum- und Belegungsinformationen, wenn diese von einem anderen Hochschulsystem bereitgestellt oder dort weiterverwendet werden.
- **HTW-Beispiel:** Eine freigegebene Anbindung könnte Raumkennungen, Gebäude, Kapazität und Ausstattung aus einem Raumverzeichnis übernehmen oder planmäßige Lehrveranstaltungen beziehen, damit belegte Zeiträume nicht als frei angezeigt werden. Eine Verbindung kann auch in die Gegenrichtung benötigte Reservierungsinformationen bereitstellen.
- **Identifizierbarkeit:** Gilt ausschließlich für die externen Systeme, Datenfelder und Übertragungsrichtungen, die im freigegebenen Schnittstellenverzeichnis des MVP festgehalten sind. Ohne freigegebene Anbindung besteht keine zusätzliche Integrationspflicht.
- **Überprüfbarkeit:** Für jede freigegebene Anbindung werden die vereinbarten Beispieldaten in den vorgesehenen Richtungen ausgetauscht. Erfüllt ist die Anforderung, wenn der jeweilige Kommunikationspartner alle vereinbarten Informationen empfangen kann und der Austausch den dokumentierten Schnittstellenregeln entspricht.

### INT-02 – Bedeutung der ausgetauschten Daten erhalten

**Anforderung:** Die Raumreservierung muss empfangene Informationen gemäß ihrer dokumentierten Bedeutung interpretieren und für die vereinbarten Raumplanungsfunktionen verwenden. Von ihr bereitgestellte Informationen müssen der für die Schnittstelle vereinbarten Bedeutung entsprechen.

- **Relevanz:** Ein erfolgreicher Datentransfer allein genügt nicht: Unterschiedliche Auslegungen von Raumkennungen, Zeiträumen oder Belegungsstatus könnten Studierende zu einem bereits belegten Raum schicken.
- **HTW-Beispiel:** Eine Lehrveranstaltung, die laut Nachbarsystem von 10:00 bis 12:00 Uhr in einem Raum stattfindet, darf nach dem Import nicht als freie Verfügbarkeit desselben Raums während dieses Zeitraums erscheinen. Eine Raumkennung muss beim Import und Export denselben Raum bezeichnen.
- **Identifizierbarkeit:** Gilt für die in jeder freigegebenen Schnittstellenbeschreibung definierten Datenfelder, Werte, Zeiteinheiten, Bedeutungen und Verwendungszwecke.
- **Überprüfbarkeit:** Für jedes vereinbarte Datenfeld werden repräsentative Testwerte ausgetauscht und mit der Schnittstellenbeschreibung abgeglichen. Erfüllt ist die Anforderung, wenn die Werte in der Raumreservierung und beim Nachbarsystem dieselbe vereinbarte Bedeutung haben und die Raumverfügbarkeit entsprechend korrekt dargestellt wird.
