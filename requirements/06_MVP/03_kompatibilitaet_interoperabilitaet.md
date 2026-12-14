## Anforderung

**INT-01 – Austausch von Raumplanungsdaten:** Für jede freigegebene Verbindung mit einem Nachbarsystem muss die Raumreservierung die vereinbarten Informationen gemäß einer dokumentierten Schnittstelle senden oder empfangen können.

**INT-02 – Bedeutung der ausgetauschten Daten erhalten:** Die Raumreservierung muss empfangene Informationen gemäß ihrer dokumentierten Bedeutung interpretieren und für die vereinbarten Raumplanungsfunktionen verwenden. Von ihr bereitgestellte Informationen müssen der für die Schnittstelle vereinbarten Bedeutung entsprechen.

## Beschreibung

Interoperabilität ist ein Untermerkmal der Kompatibilität nach ISO/IEC 25010:2023. Sie bedeutet, dass ein Produkt Informationen mit anderen Produkten austauschen und die empfangenen Informationen nutzen kann. Die Beispiele beschreiben mögliche HTW-Anbindungen, nicht automatisch den Umfang des MVP.

**INT-01 – Relevanz und HTW-Beispiel:** Verlässlicher Informationsaustausch ist nötig, wenn die Raumplanung Daten eines anderen Hochschulsystems bezieht oder eigene Daten dort bereitstellt. Eine freigegebene Anbindung könnte Raumkennungen, Gebäude, Kapazität und Ausstattung aus einem Raumverzeichnis übernehmen oder planmäßige Lehrveranstaltungen beziehen. Ohne freigegebene Anbindung entsteht keine zusätzliche Integrationspflicht.

**INT-01 – Identifizierbarkeit und Überprüfung:** Die Anforderung gilt ausschließlich für Systeme, Datenfelder und Übertragungsrichtungen im freigegebenen Schnittstellenverzeichnis. Für jede Anbindung werden Beispieldaten in den vorgesehenen Richtungen ausgetauscht. Erfüllt ist die Anforderung, wenn der jeweilige Kommunikationspartner alle vereinbarten Informationen gemäß den dokumentierten Schnittstellenregeln empfangen kann.

**INT-02 – Relevanz und HTW-Beispiel:** Ein technisch erfolgreicher Datentransfer genügt nicht, wenn Raumkennungen oder Belegungszeiten unterschiedlich ausgelegt werden. Eine laut Nachbarsystem von 10:00 bis 12:00 Uhr belegte Lehrveranstaltung darf nach dem Import nicht als freie Verfügbarkeit desselben Raums während dieses Zeitraums erscheinen.

**INT-02 – Identifizierbarkeit und Überprüfung:** Die Anforderung gilt für die in jeder Schnittstellenbeschreibung festgelegten Datenfelder, Werte, Zeiteinheiten, Bedeutungen und Verwendungszwecke. Repräsentative Testwerte werden mit der Beschreibung abgeglichen. Erfüllt ist die Anforderung, wenn empfangene und bereitgestellte Werte bei beiden Systemen dieselbe vereinbarte Bedeutung haben und die Raumverfügbarkeit entsprechend korrekt dargestellt wird.
