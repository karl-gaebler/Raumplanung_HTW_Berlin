# 1. Funktionale Eignung (Functional Suitability)

## Anforderung
Jeder Raum muss dauerhaft durch eine eindeutige, unveränderliche ID identifizierbar sein; dieselbe Raum-ID darf nur zu einem einzigen Raumdatensatz existieren.

## Beschreibung
Der Raumdatensatz muss neben der ID mindestens Gebäude, Raumnummer, Kapazität und Raumnutzung enthalten. Um widersprüchliche Buchungen zu verhindern, darf ein zweiter Datensatz mit derselben ID nicht angelegt oder akzeptiert werden. Bei Namensänderungen oder Umnummerierungen bleibt die ursprüngliche ID erhalten und nur die beschreibenden Daten werden aktualisiert.
