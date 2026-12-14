# Kapitel 6 – Informationssicherheit: Daten und Zugang (ISO/IEC 25010:2023)

## Ziel und Relevanz

Die Raumplanung verarbeitet öffentliche Raumangaben und Reservierungsdaten, die je nach Inhalt Rückschlüsse auf Studierende oder deren Arbeitsgruppen zulassen können. Informationssicherheit stellt sicher, dass Daten vertraulich und korrekt bleiben und Nutzer tatsächlich die Identität besitzen, mit der sie auf Räume oder Reservierungen zugreifen.

## Anforderungen

### SEC-01 – Vertraulichkeit

**Anforderung:** Die Raumreservierung muss zugriffsbeschränkte Informationen vor Offenlegung an nicht berechtigte Nutzer oder Systeme schützen und darf nur die Informationen anzeigen, die für die jeweilige Rolle freigegeben sind.

- **Relevanz:** Es kann sinnvoll sein, dass Studierende sehen, ob ein Raum verfügbar ist, ohne dabei den Namen oder die Gruppe der Personen zu erfahren, die ihn reserviert haben.
- **HTW-Beispiel:** Raum, Gebäude, Kapazität und Ausstattung können nach Freigabe für die Raumsuche sichtbar sein. Name, Studiengruppe oder Angaben zur geplanten Projektarbeit in einer Reservierung sind dagegen Beispiele für Daten, deren Sichtbarkeit das Berechtigungskonzept gesondert regeln muss.
- **Identifizierbarkeit:** Gilt für alle im Daten- und Berechtigungskonzept als zugriffsbeschränkt markierten Daten sowie für die dort definierten Rollen und Freigaben.
- **Überprüfbarkeit:** Für jede zugriffsbeschränkte Datenart werden Zugriffe mit berechtigten und nicht berechtigten Rollen geprüft. Erfüllt ist die Anforderung, wenn berechtigte Rollen nur die für sie freigegebenen Informationen erhalten und andere Rollen diese Informationen nicht einsehen können.

### SEC-02 – Integrität

**Anforderung:** Die Raumreservierung muss Raum- und Reservierungsdaten vor unbefugter oder unbemerkter Veränderung schützen und sicherstellen, dass gültige Daten die festgelegten fachlichen Konsistenzbedingungen erfüllen.

- **Relevanz:** Falsche Raumangaben oder manipulierte Reservierungen können Studierende zu einem nicht verfügbaren Raum schicken oder eine gültige Gruppenreservierung verdrängen.
- **HTW-Beispiel:** Eine Person darf nicht die Reservierung einer anderen Gruppe ändern oder stornieren. Zwei Anfragen für denselben Raum und überlappende Zeiträume dürfen nicht beide als gültige Reservierung bestätigt werden.
- **Identifizierbarkeit:** Gilt für Raumangaben, Verfügbarkeiten und Reservierungen sowie für die im Daten- und Berechtigungskonzept festgelegten Änderungsrechte und Konsistenzbedingungen. Dazu gehört mindestens, dass derselbe Raum nicht für überlappende Zeiträume mehrfach gültig reserviert wird.
- **Überprüfbarkeit:** Es werden unberechtigte Änderungsversuche und gleichzeitige Anfragen für denselben Raum und überlappende Zeiträume geprüft. Erfüllt ist die Anforderung, wenn nicht berechtigte Änderungen abgewiesen oder als nicht vertrauenswürdig erkennbar werden und höchstens eine der widersprüchlichen Reservierungen als gültig bestätigt wird.

### SEC-03 – Authentizität

**Anforderung:** Vor dem Zugriff auf geschützte Raumplanungsfunktionen oder Informationen muss die Raumreservierung die Identität des Nutzers oder Nachbarsystems gemäß dem festgelegten Berechtigungskonzept verlässlich feststellen.

- **Relevanz:** Die Anwendung muss unterscheiden können, wer eine Reservierung erstellt, verwaltet oder einsehen darf, statt Aktionen allein aufgrund einer frei eingegebenen Kennung zuzulassen.
- **HTW-Beispiel:** Eine Studierendenidentität darf eigene Reservierungen verwalten; eine für die Raumverwaltung freigegebene Identität kann weitergehende Raumdaten pflegen. Ob dafür ein HTW-Konto, ein Hochschul-Login oder ein anderer freigegebener Anmeldeweg genutzt wird, legt die Betriebsumgebung fest.
- **Identifizierbarkeit:** Gilt für alle geschützten Funktionen und Informationen sowie für jede zugelassene Nutzer- und Systemrolle im Berechtigungskonzept.
- **Überprüfbarkeit:** Zugriffsversuche ohne gültigen Identitätsnachweis und mit gültigen Identitäten unterschiedlicher Rollen werden für die geschützten Funktionen geprüft. Erfüllt ist die Anforderung, wenn nicht festgestellte Identitäten keinen geschützten Zugriff erhalten und festgestellte Identitäten nur die ihrer Rolle zugewiesenen Funktionen nutzen können.
