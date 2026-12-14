# Kapitel 6 – Informationssicherheit: Daten und Zugang (ISO/IEC 25010:2023)

## Ziel und Relevanz

Informationssicherheit schützt Daten und Funktionen vor unbefugtem Zugriff oder Veränderung und stellt sicher, dass Nutzer und beteiligte Systeme die Identität besitzen, die sie vorgeben. Für die Raumreservierung betrifft dies Raum- und Belegungsdaten sowie gegebenenfalls personenbezogene Kontodaten. Die konkreten Datenklassen und Zugriffsrollen werden im Projekt festgelegt; die Anforderungen schreiben keine bestimmte technische Lösung vor.

## Anforderungen

### SEC-01 – Vertraulichkeit

**Anforderung:** Die Raumreservierung muss Informationen, die gemäß der festgelegten Datenklassifizierung zugriffsbeschränkt sind, vor Offenlegung gegenüber nicht berechtigten Nutzern und Systemen schützen.

- **Relevanz:** Unberechtigte Offenlegung von Kontodaten oder nicht öffentlichen Reservierungsdetails kann die Privatsphäre von Studierenden beeinträchtigen.
- **Identifizierbarkeit:** Gilt für alle als zugriffsbeschränkt klassifizierten Informationen und die dazu im Berechtigungskonzept festgelegten Rollen.
- **Überprüfbarkeit:** Für jede zugriffsbeschränkte Informationsart werden Zugriffe mit berechtigten und nicht berechtigten Identitäten geprüft. Die Anforderung ist erfüllt, wenn berechtigte Identitäten die jeweils freigegebenen Informationen erhalten und nicht berechtigte Identitäten keinen Zugriff darauf erhalten.

### SEC-02 – Integrität

**Anforderung:** Die Raumreservierung muss gespeicherte Informationen vor unbefugter oder unbemerkter Veränderung schützen und die im fachlichen Datenmodell festgelegten Konsistenzbedingungen für Raum- und Reservierungsdaten einhalten.

- **Relevanz:** Unbefugte oder unbemerkte Änderungen können zu falschen Belegungsinformationen und unzuverlässiger Raumplanung führen.
- **Identifizierbarkeit:** Gilt für die geschützten Datenobjekte, erlaubten Änderungsrollen und Konsistenzbedingungen, die im Daten- und Berechtigungskonzept festgelegt sind; dazu gehört insbesondere, dass ein Raum nicht für überlappende Zeiträume mehrfach gültig reserviert wird.
- **Überprüfbarkeit:** Es werden unberechtigte Änderungsversuche und Änderungen, die eine festgelegte Konsistenzbedingung verletzen, geprüft. Die Anforderung ist erfüllt, wenn solche Änderungen abgewiesen oder als nicht vertrauenswürdig erkennbar werden und gültige Änderungen die festgelegten Konsistenzbedingungen einhalten.

### SEC-03 – Authentizität

**Anforderung:** Vor dem Zugriff auf geschützte Funktionen oder Informationen muss die Raumreservierung die Identität des Nutzers oder Nachbarsystems entsprechend dem festgelegten Berechtigungskonzept verlässlich feststellen.

- **Relevanz:** Verlässliche Identitätsfeststellung ermöglicht es, Zugriff auf geschützte Funktionen zu beschränken und Aktionen den dafür verantwortlichen Identitäten zuzuordnen.
- **Identifizierbarkeit:** Gilt für alle geschützten Funktionen und Informationen sowie für jede zugelassene Nutzer- oder Systemrolle im Berechtigungskonzept.
- **Überprüfbarkeit:** Zugriffsversuche mit gültigen, ungültigen und fehlenden Identitätsnachweisen werden für jede geschützte Rolle geprüft. Die Anforderung ist erfüllt, wenn nur erfolgreich festgestellte Identitäten gemäß ihren zugewiesenen Berechtigungen Zugriff erhalten und nicht festgestellte Identitäten abgewiesen werden.
