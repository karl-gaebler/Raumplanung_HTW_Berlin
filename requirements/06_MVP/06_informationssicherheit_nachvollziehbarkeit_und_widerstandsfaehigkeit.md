# Kapitel 6 – Informationssicherheit: Nachvollziehbarkeit und Widerstandsfähigkeit (ISO/IEC 25010:2023)

## Ziel und Relevanz

Bei der HTW-Raumplanung können strittige Änderungen, versehentliche Stornierungen oder missbräuchliche Zugriffe den Zugang zu Gruppenarbeitsräumen beeinträchtigen. Nichtabstreitbarkeit macht festgelegte Aktionen technisch belegbar; Verantwortlichkeit ermöglicht die Rekonstruktion relevanter Änderungen; Widerstandsfähigkeit beschreibt das sichere Verhalten des Systems unter Angriffen.

## Anforderungen

### SEC-04 – Nichtabstreitbarkeit

**Anforderung:** Für als nachweispflichtig festgelegte Aktionen muss die Raumreservierung einen geschützten Nachweis speichern, der die Aktion einer festgestellten Identität und einem Zeitpunkt zuordnet und nachträgliche unbemerkte Änderungen erkennen lässt.

- **Relevanz:** Bei einer strittigen Reservierung muss nachvollziehbar sein, ob ein Nutzer sie erstellt, geändert oder storniert hat. Die technische Zuordnung allein behauptet keine rechtliche Beweiskraft.
- **HTW-Beispiel:** Wenn eine Gruppe bestreitet, ihre Reservierung storniert zu haben, muss für eine als nachweispflichtig definierte Stornierung erkennbar sein, welches Konto sie ausgelöst hat und wann.
- **Identifizierbarkeit:** Gilt für die im Sicherheits- und Berechtigungskonzept als nachweispflichtig gekennzeichneten Aktionen, beispielsweise das Erstellen, Ändern oder Stornieren einer Reservierung durch Studierende oder Raumverwaltung.
- **Überprüfbarkeit:** Für jede nachweispflichtige Aktionsart werden Testaktionen ausgeführt und die zugehörigen Nachweise geprüft. Erfüllt ist die Anforderung, wenn jeder Nachweis die festgestellte Identität und den Zeitpunkt enthält und eine nachträgliche Veränderung erkennbar ist.

### SEC-05 – Verantwortlichkeit und Nachvollziehbarkeit

**Anforderung:** Die Raumreservierung muss die festgelegten sicherheitsrelevanten Ereignisse so erfassen, dass eine berechtigte Prüfinstanz rekonstruieren kann, wer wann welche Aktion an welchem Raum oder welcher Reservierung mit welchem Ergebnis ausgeführt hat.

- **Relevanz:** Eine nachvollziehbare Historie hilft, Rückfragen zu beantworten und versehentliche oder unberechtigte Änderungen an Raumbelegungen zu untersuchen.
- **HTW-Beispiel:** Bei einem Wechsel des reservierten Zeitraums soll die Raumverwaltung erkennen können, welche Identität die ursprüngliche Buchung geändert hat, welcher Zeitraum vorher galt und welcher danach eingetragen wurde.
- **Identifizierbarkeit:** Gilt für die im Sicherheits- und Berechtigungskonzept als protokollierungspflichtig gekennzeichneten Ereignisse sowie für die dort festgelegten Ereignisdaten, Einsichtsberechtigungen und Aufbewahrungsdauer.
- **Überprüfbarkeit:** Für jede protokollierungspflichtige Ereignisart wird ein Testereignis erzeugt und durch eine berechtigte Prüfinstanz nachvollzogen. Erfüllt ist die Anforderung, wenn Identität, Zeitpunkt, Aktion, betroffenes Objekt, Ergebnis und – bei Änderungen – vorheriger und neuer Zustand korrekt rekonstruierbar sind und die Einsichtsberechtigungen eingehalten werden.

### SEC-06 – Widerstandsfähigkeit

**Anforderung:** Bei den für die Raumreservierung festgelegten Angriffsszenarien muss das System seine Sicherheitsfunktionen aufrechterhalten und berechtigten Nutzern die sicher ausführbaren Kernfunktionen ermöglichen. Ein Angriff darf weder unberechtigten Zugriff noch unbemerkte Änderungen oder eine fälschlich bestätigte Reservierung verursachen.

- **Relevanz:** Die Raumreservierung soll auch bei missbräuchlichen Zugriffen verlässliche Auskünfte über freie Räume geben und darf keine falschen Buchungen erzeugen.
- **HTW-Beispiel:** Zu prüfende Szenarien können unberechtigte Versuche umfassen, Reservierungsdetails anderer Gruppen einzusehen, eine fremde Reservierung zu ändern oder einen bereits belegten Zeitraum zu buchen. Diese Beispiele sind anhand des tatsächlichen Bedrohungsmodells zu priorisieren.
- **Identifizierbarkeit:** Gilt für die im freigegebenen Bedrohungsmodell festgelegten Angriffsszenarien, die geschützten Raumplanungsdaten und die zugehörigen Sicherheits- und Kernfunktionen.
- **Überprüfbarkeit:** Die festgelegten Szenarien werden in einer Sicherheitsprüfung geprüft. Erfüllt ist die Anforderung, wenn kein Szenario zu unberechtigtem Zugriff, unbemerkter Veränderung geschützter Daten oder einer fälschlich bestätigten Reservierung führt, die Sicherheitsfunktionen wirksam bleiben und berechtigte Testnutzer die im jeweiligen Szenario sicher ausführbaren Kernfunktionen nutzen können.
