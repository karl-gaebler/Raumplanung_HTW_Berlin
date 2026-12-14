# Kapitel 6 – Informationssicherheit: Nachvollziehbarkeit und Widerstandsfähigkeit (ISO/IEC 25010:2023)

## Ziel und Relevanz

Sicherheitsrelevante Aktionen müssen einer Identität zugeordnet und im erforderlichen Umfang nachvollzogen werden können. Außerdem soll die Raumreservierung ihre Sicherheitsfunktionen auch dann aufrechterhalten, wenn sie gezielten Angriffen ausgesetzt ist. Die Anforderungen unterscheiden die technische Belegbarkeit einzelner Aktionen (Nichtabstreitbarkeit), die Rekonstruktion relevanter Aktivitäten (Verantwortlichkeit) und das Verhalten unter Angriffen (Widerstandsfähigkeit).

## Anforderungen

### SEC-04 – Nichtabstreitbarkeit

**Anforderung:** Für Aktionen, die im Sicherheits- und Berechtigungskonzept als nachweispflichtig festgelegt sind, muss die Raumreservierung einen geschützten Nachweis speichern, der die Aktion ihrer feststellbaren Identität und ihrem Zeitpunkt zuordnet und nachträgliche unbemerkte Änderungen erkennen lässt.

- **Relevanz:** Bei strittigen Aktionen wie einer Reservierungsänderung muss technisch nachvollziehbar sein, welche Identität die Aktion ausgelöst hat. Daraus wird keine bestimmte rechtliche Beweiskraft abgeleitet.
- **Identifizierbarkeit:** Gilt für die im Sicherheits- und Berechtigungskonzept als nachweispflichtig markierten Aktionen und deren festgelegte Identitäts-, Zeit- und Nachweisdaten.
- **Überprüfbarkeit:** Für jede nachweispflichtige Aktionsart werden Testaktionen ausgeführt und die zugehörigen Nachweise geprüft. Die Anforderung ist erfüllt, wenn jeder Nachweis die festgelegte Identität und den Zeitpunkt enthält und eine nachträgliche Veränderung erkennbar ist.

### SEC-05 – Verantwortlichkeit und Nachvollziehbarkeit

**Anforderung:** Die Raumreservierung muss die im Sicherheits- und Berechtigungskonzept festgelegten sicherheitsrelevanten Ereignisse so erfassen, dass eine berechtigte Prüfinstanz die beteiligte Identität, die Aktion, das betroffene Objekt, den Zeitpunkt und das Ergebnis rekonstruieren kann.

- **Relevanz:** Eine nachvollziehbare Ereignishistorie unterstützt die Untersuchung von Fehlbedienungen, strittigen Änderungen und Sicherheitsvorfällen.
- **Identifizierbarkeit:** Gilt für die im Sicherheits- und Berechtigungskonzept als protokollierungspflichtig gekennzeichneten Ereignisse und die dort festgelegten Aufbewahrungs- und Einsichtsberechtigungen.
- **Überprüfbarkeit:** Für jede protokollierungspflichtige Ereignisart wird ein Testereignis erzeugt und die Rekonstruktion durch eine berechtigte Prüfinstanz geprüft. Die Anforderung ist erfüllt, wenn alle festgelegten Ereignisdaten korrekt vorliegen, innerhalb der festgelegten Aufbewahrungsdauer verfügbar und vor unberechtigter Einsicht geschützt sind.

### SEC-06 – Widerstandsfähigkeit

**Anforderung:** Die Raumreservierung muss bei den im Bedrohungsmodell festgelegten Angriffsszenarien ihre Sicherheitsfunktionen aufrechterhalten und berechtigten Nutzern die vereinbarten Kernfunktionen weiterhin ermöglichen, soweit diese im jeweiligen Szenario sicher ausführbar sind. Angriffe dürfen nicht zu unberechtigtem Zugriff, unbemerkter Veränderung geschützter Daten oder einer fälschlich bestätigten Reservierung führen.

- **Relevanz:** Ein hochschulweit erreichbares System kann Ziel missbräuchlicher Zugriffe oder gezielter Angriffe werden. Die geforderte Widerstandsfähigkeit muss sich an den Risiken des konkreten Betriebs orientieren.
- **Identifizierbarkeit:** Gilt für die im freigegebenen Bedrohungsmodell dokumentierten Angriffsszenarien, geschützten Daten und Sicherheitsfunktionen des MVP.
- **Überprüfbarkeit:** Die im Bedrohungsmodell festgelegten Szenarien werden in einer Sicherheitsprüfung nachvollzogen. Die Anforderung ist erfüllt, wenn berechtigte Testnutzer die im jeweiligen Szenario sicher ausführbaren Kernfunktionen weiterhin nutzen können, die Sicherheitsfunktionen gemäß Berechtigungskonzept wirksam bleiben und kein Szenario zu unberechtigtem Zugriff, unbemerkter Veränderung geschützter Daten oder einer fälschlich als erfolgreich bestätigten Reservierung führt.
