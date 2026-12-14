# Kapitel 3 – Kompatibilität: Interoperabilität (ISO/IEC 25010:2023)

## Ziel und Relevanz

Interoperabilität beschreibt, dass ein Softwareprodukt mit anderen Produkten Informationen austauschen und die ausgetauschten Informationen nutzen kann. Für die Raumreservierung betrifft das insbesondere mögliche Systeme für Raumstammdaten oder Belegungen. Konkrete Nachbarsysteme sind bisher nicht festgelegt; die Anforderungen gelten für jede künftig freigegebene Integration und setzen keine bestimmte Technologie voraus.

## Anforderungen

### INT-01 – Informationsaustausch über freigegebene Schnittstellen

**Anforderung:** Für jede freigegebene Verbindung mit einem Nachbarsystem muss die Raumreservierung Informationen gemäß einer dokumentierten und mit dem Nachbarsystem abgestimmten Schnittstelle austauschen können.

- **Relevanz:** Verlässlicher Informationsaustausch ist Voraussetzung dafür, dass die Raumreservierung Daten eines Nachbarsystems beziehen oder eigene Daten dort bereitstellen kann, ohne an eine bestimmte Schnittstellentechnologie gebunden zu sein.
- **Identifizierbarkeit:** Gilt ausschließlich für die externen Systeme und Datenflüsse, die im freigegebenen Schnittstellenverzeichnis des MVP aufgeführt sind. Sind keine externen Verbindungen freigegeben, entsteht daraus keine zusätzliche Integrationspflicht.
- **Überprüfbarkeit:** Für jede aufgeführte Verbindung wird ein Austausch mit den vereinbarten Testdaten durchgeführt. Die Anforderung ist erfüllt, wenn die Schnittstelle die vereinbarten Informationen in beide vorgesehenen Richtungen übertragen kann und der jeweilige Kommunikationspartner sie empfangen kann.

### INT-02 – Bedeutung ausgetauschter Informationen erhalten

**Anforderung:** Die Raumreservierung muss über eine freigegebene Schnittstelle empfangene Informationen gemäß ihrer dokumentierten Bedeutung interpretieren und für die vereinbarten Funktionen verwenden; bereitgestellte Informationen müssen der für diese Schnittstelle vereinbarten Bedeutung entsprechen.

- **Relevanz:** Ein technisch erfolgreicher Austausch reicht nicht aus, wenn beispielsweise Raumkennungen, Verfügbarkeiten oder Zeitangaben unterschiedlich ausgelegt werden.
- **Identifizierbarkeit:** Gilt für die in jeder Schnittstellenbeschreibung festgelegten Datenfelder, Wertebereiche, Bedeutungen und Verwendungszwecke.
- **Überprüfbarkeit:** Für jedes vereinbarte Datenfeld werden repräsentative Testwerte ausgetauscht und mit der Schnittstellenbeschreibung verglichen. Die Anforderung ist erfüllt, wenn empfangene Werte korrekt interpretiert und verwendet sowie bereitgestellte Werte semantisch korrekt abgebildet werden.
