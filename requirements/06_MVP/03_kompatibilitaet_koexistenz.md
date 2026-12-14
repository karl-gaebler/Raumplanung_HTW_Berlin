# Kapitel 3 – Kompatibilität: Koexistenz (ISO/IEC 25010:2023)

## Ziel und Relevanz

Koexistenz beschreibt, dass ein Softwareprodukt seine Funktionen erfüllt und dabei eine gemeinsame Umgebung und Ressourcen mit anderen Produkten nutzen kann, ohne diese nachteilig zu beeinflussen. Diese grundlegende Anforderung bleibt unabhängig von konkreten Servern, Browsern oder eingesetzten Nachbarsystemen relevant.

## Anforderungen

### KOE-01 – Koexistenz ohne nachteilige Beeinträchtigung

**Anforderung:** Die Raumreservierung muss in jeder freigegebenen Betriebsumgebung parallel zu den dort vorgesehenen Anwendungen betrieben werden können. Dabei muss sie ihre vereinbarten Kernfunktionen erfüllen, innerhalb des für sie festgelegten Ressourcenbudgets bleiben und darf die vereinbarte Mindestfunktion oder Leistung anderer Anwendungen nicht beeinträchtigen.

- **Relevanz:** Die Raumreservierung muss neben anderen Diensten der Hochschule funktionieren, ohne deren Betrieb zu stören oder selbst durch Ressourcenkonflikte auszufallen.
- **Identifizierbarkeit:** Gilt für alle für den Betrieb freigegebenen Umgebungen, die darin vorgesehenen Nachbaranwendungen und die vereinbarten Kernfunktionen „Räume anzeigen“ sowie „Reservierung erstellen und stornieren“. Das Ressourcenbudget und die Mindestkriterien der Nachbaranwendungen werden je Betriebsumgebung in deren Betriebsprofil festgehalten.
- **Überprüfbarkeit:** In jeder freigegebenen Umgebung werden die Kernfunktionen unter repräsentativer Last ausgeführt, während die vorgesehenen Nachbaranwendungen aktiv sind. Die Anforderung ist erfüllt, wenn die Raumreservierung ihr Ressourcenbudget einhält, ihre Kernfunktionen erfolgreich bleiben und die Nachbaranwendungen ihre im Betriebsprofil festgelegten Mindestkriterien weiterhin erfüllen.
