# Kapitel 3 – Kompatibilität: Koexistenz

## Ziel und Relevanz

Die Raumreservierung soll in der vorgesehenen HTW-Betriebsumgebung nutzbar sein, ohne andere Anwendungen oder betriebliche Schutzmaßnahmen zu beeinträchtigen. Relevant sind insbesondere die freigegebenen Server- und Client-Systeme sowie dort eingesetzte Sicherheitssoftware.

## Anforderungen

### KOE-01 – Betrieb neben vorhandener Software

**Anforderung:** Die Anwendung muss in der für den MVP freigegebenen Betriebsumgebung parallel zu den dort eingesetzten Anwendungen und Sicherheitswerkzeugen betrieben werden können, ohne deren Betrieb oder die Kernfunktionen der Raumreservierung zu beeinträchtigen.

- **Relevanz:** Ein Konflikt mit vorhandenen Diensten oder Sicherheitswerkzeugen könnte den Zugriff auf die Raumreservierung verhindern oder andere HTW-Dienste stören.
- **Identifizierbarkeit:** Gilt für die in der Betriebsfreigabe dokumentierten Server-, Browser- und Sicherheitssoftware-Versionen sowie für die Kernfunktionen „Räume anzeigen“ und „Reservierung erstellen oder stornieren“.
- **Überprüfbarkeit:** Die Kernfunktionen werden auf jeder freigegebenen Umgebung ausgeführt, während die dort aufgeführten Anwendungen und Sicherheitswerkzeuge aktiv sind. Die Anforderung ist erfüllt, wenn die Funktionen erfolgreich abgeschlossen werden und keine von der Anwendung verursachte Blockierung, Fehlermeldung oder Störung eines aufgeführten Nachbarsystems auftritt.

### KOE-02 – Einhaltung betrieblicher Grenzen

**Anforderung:** Die Anwendung muss ausschließlich die in der Betriebsfreigabe dokumentierten Netzwerkports und Systemberechtigungen verwenden und darf keine Änderungen an Sicherheitsrichtlinien oder Konfigurationen anderer Anwendungen voraussetzen.

- **Relevanz:** Ungeplante Ports oder privilegierte Änderungen können mit IT-Richtlinien kollidieren und den sicheren Betrieb verhindern.
- **Identifizierbarkeit:** Gilt für die Installations- und Betriebskonfiguration des MVP in der freigegebenen HTW-Umgebung.
- **Überprüfbarkeit:** Die verwendeten Ports und Berechtigungen werden mit der Betriebsfreigabe abgeglichen. Die Anforderung ist erfüllt, wenn alle verwendeten Ports dort aufgeführt sind und der Betrieb ohne Änderungen an fremden Sicherheitsrichtlinien oder Anwendungskonfigurationen möglich ist.
