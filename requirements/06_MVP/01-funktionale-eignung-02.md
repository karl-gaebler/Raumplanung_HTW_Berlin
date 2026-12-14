# 1. Funktionale Eignung (Functional Suitability)

## Anforderung
Eine Reservierung muss genau auf einen vorhandenen Raum verweisen und darf dessen Verfügbarkeit nur für einen eindeutig begrenzten Zeitraum beanspruchen.

## Beschreibung
Jede Buchung enthält die Raum-ID, Benutzer-ID, Startzeit, Endzeit und einen Status. Die Endzeit muss nach der Startzeit liegen, der Raum muss existieren und der Zeitpunkt darf sich nicht mit einer bestätigten Reservierung desselben Raums überschneiden. Ungültige oder doppelte Buchungsversuche werden abgewiesen und dürfen keine Teilreservierung hinterlassen.
