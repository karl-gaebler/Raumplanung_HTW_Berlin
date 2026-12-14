## Anforderung

**SEC-01 – Vertraulichkeit:** Die Raumreservierung muss zugriffsbeschränkte Informationen vor Offenlegung an nicht berechtigte Nutzer oder Systeme schützen und darf nur die Informationen anzeigen, die für die jeweilige Rolle freigegeben sind.

**SEC-02 – Integrität:** Die Raumreservierung muss Raum- und Reservierungsdaten vor unbefugter oder unbemerkter Veränderung schützen und sicherstellen, dass gültige Daten die festgelegten fachlichen Konsistenzbedingungen erfüllen.

**SEC-03 – Authentizität:** Vor dem Zugriff auf geschützte Raumplanungsfunktionen oder Informationen muss die Raumreservierung die Identität des Nutzers oder Nachbarsystems gemäß dem festgelegten Berechtigungskonzept verlässlich feststellen.

## Beschreibung

Diese Anforderungen betreffen Untermerkmale der Informationssicherheit nach ISO/IEC 25010:2023. Für die Raumplanung müssen öffentliche Raumangaben von persönlichen oder anderweitig zugriffsbeschränkten Reservierungsdaten unterschieden werden. Datenklassen und Rollen sind im Berechtigungskonzept festzulegen; die Anforderungen schreiben keine bestimmte technische Lösung vor.

**SEC-01 – Relevanz, HTW-Beispiel und Überprüfung:** Studierende können beispielsweise sehen dürfen, ob ein Raum verfügbar ist, ohne den Namen oder die Gruppe der reservierenden Personen zu erfahren. Raum, Gebäude, Kapazität und Ausstattung sowie Name, Studiengruppe und Angaben zur Projektarbeit sind entsprechend ihrer festgelegten Freigabe zu behandeln. Für jede zugriffsbeschränkte Datenart werden Zugriffe mit berechtigten und nicht berechtigten Rollen geprüft. Erfüllt ist die Anforderung, wenn berechtigte Rollen nur freigegebene Informationen erhalten und andere Rollen diese nicht einsehen können.

**SEC-02 – Relevanz, HTW-Beispiel und Überprüfung:** Falsche Raumangaben oder manipulierte Reservierungen können Studierende zu einem nicht verfügbaren Raum schicken oder eine gültige Gruppenreservierung verdrängen. Eine Person darf beispielsweise nicht die Reservierung einer anderen Gruppe ändern oder stornieren; zwei Anfragen für denselben Raum und überlappende Zeiträume dürfen nicht beide als gültig bestätigt werden. Die Anforderung gilt für Raumangaben, Verfügbarkeiten, Reservierungen, Änderungsrechte und Konsistenzbedingungen des Daten- und Berechtigungskonzepts. Geprüft werden unberechtigte Änderungsversuche und gleichzeitige Anfragen für überlappende Zeiträume. Erfüllt ist die Anforderung, wenn unberechtigte Änderungen abgewiesen oder als nicht vertrauenswürdig erkennbar werden und höchstens eine widersprüchliche Reservierung als gültig bestätigt wird.

**SEC-03 – Relevanz, HTW-Beispiel und Überprüfung:** Eine verlässlich festgestellte Identität ermöglicht es, Berechtigungen anzuwenden und Aktionen einem Nutzer zuzuordnen. Beispielsweise kann eine Studierendenidentität eigene Reservierungen verwalten, während eine für die Raumverwaltung freigegebene Identität Raumdaten pflegt. Der konkrete Anmeldeweg, etwa ein freigegebener HTW-Zugang, wird durch die Betriebsumgebung bestimmt. Zugriffsversuche ohne gültigen Nachweis sowie mit gültigen Identitäten unterschiedlicher Rollen werden geprüft. Erfüllt ist die Anforderung, wenn nicht festgestellte Identitäten keinen geschützten Zugriff erhalten und festgestellte Identitäten nur die ihrer Rolle zugewiesenen Funktionen nutzen können.
