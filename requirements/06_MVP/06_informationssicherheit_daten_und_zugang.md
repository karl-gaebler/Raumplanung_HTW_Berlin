# Kapitel 6 – Informationssicherheit: Daten und Zugang

## Ziel und Relevanz

Die Raumreservierung verarbeitet mindestens Raum- und Belegungsdaten; sofern Konten oder Namen verwendet werden, verarbeitet sie außerdem personenbezogene Daten. Diese müssen vor unberechtigter Einsicht und Veränderung geschützt werden. Zugleich muss nachvollziehbar sein, welcher angemeldete Nutzer eine Aktion ausgelöst hat.

## Anforderungen

### SEC-01 – Vertraulichkeit

**Anforderung:** Der MVP darf personenbezogene Kontodaten und nicht öffentliche Reservierungsdetails nur Nutzern und Administratoren anzeigen, die für den jeweiligen Datenzugriff berechtigt sind.

- **Relevanz:** Unberechtigte Offenlegung kann die Privatsphäre von Studierenden beeinträchtigen.
- **Identifizierbarkeit:** Gilt für alle personenbezogenen Kontodaten und nicht öffentlichen Reservierungsdetails, die der MVP speichert oder anzeigt.
- **Überprüfbarkeit:** Mit mindestens einem berechtigten Nutzerkonto, einem nicht berechtigten Nutzerkonto und einem nicht angemeldeten Zugriff werden die geschützten Ansichten und Datenschnittstellen geprüft. Die Anforderung ist erfüllt, wenn nur berechtigte Konten die jeweiligen Daten erhalten und die übrigen Zugriffe keinen geschützten Inhalt offenlegen.

### SEC-02 – Integrität von Raum- und Reservierungsdaten

**Anforderung:** Der MVP muss Änderungen an Räumen und Reservierungen auf berechtigte Aktionen beschränken und verhindern, dass für denselben Raum widersprüchliche Reservierungen für überlappende Zeiträume als gültig gespeichert werden.

- **Relevanz:** Manipulierte oder widersprüchliche Belegungen würden die Verlässlichkeit der Raumplanung untergraben.
- **Identifizierbarkeit:** Gilt für Raumdaten, Reservierungszeitraum, reservierenden Nutzer sowie Erstellen, Ändern und Stornieren einer Reservierung.
- **Überprüfbarkeit:** Es wird versucht, Reservierungsdaten ohne Berechtigung zu ändern sowie für denselben Raum überlappende Reservierungen anzulegen. Die Anforderung ist erfüllt, wenn unberechtigte Änderungen abgewiesen werden und höchstens eine der konkurrierenden überlappenden Reservierungen als gültig gespeichert ist.

### SEC-03 – Authentizität der Nutzer

**Anforderung:** Der MVP muss geschützte Funktionen einer eindeutig angemeldeten Nutzeridentität zuordnen und den Zugriff auf diese Funktionen ohne gültige Anmeldung verweigern.

- **Relevanz:** Ohne verlässliche Identitätszuordnung können Reservierungen nicht sicher einem Nutzer zugeordnet und Berechtigungen nicht durchgesetzt werden.
- **Identifizierbarkeit:** Gilt für alle Funktionen, die personenbezogene Daten anzeigen oder Reservierungen erstellen, ändern oder stornieren; die dafür zugelassene Anmeldemethode ist in der Betriebsfreigabe festgelegt.
- **Überprüfbarkeit:** Geschützte Funktionen werden ohne Anmeldung, mit ungültigen Anmeldedaten und mit einer gültigen Nutzeridentität aufgerufen. Die Anforderung ist erfüllt, wenn die ersten beiden Zugriffe verweigert und Aktionen eines gültig angemeldeten Nutzers seiner Nutzeridentität zugeordnet werden.
