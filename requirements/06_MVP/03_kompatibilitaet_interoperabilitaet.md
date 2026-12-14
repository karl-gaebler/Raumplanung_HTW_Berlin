# Kapitel 3 – Kompatibilität: Interoperabilität

## Ziel und Relevanz

Der MVP unterstützt Studierende dabei, freie Räume für gemeinsame Projektarbeit zu finden und zu reservieren. Wenn dafür Daten oder Funktionen mit einem Nachbarsystem ausgetauscht werden müssen, ist ein eindeutig definierter und testbarer Austausch erforderlich. Konkrete Nachbarsysteme und Schnittstellen sind im bisherigen Projektstand nicht festgelegt; diese Anforderungen machen ihre Festlegung zur Voraussetzung für eine Integration.

## Anforderungen

### INT-01 – Dokumentation vereinbarter Schnittstellen

**Anforderung:** Vor der Umsetzung jeder Anbindung an ein Nachbarsystem müssen dessen verantwortliche Stelle, Zweck, ausgetauschte Daten, Schnittstellenformat, Übertragungsweg und Fehlerverhalten dokumentiert und von den zuständigen Projektverantwortlichen freigegeben sein.

- **Relevanz:** Unklare oder nicht verfügbare Fremdschnittstellen gefährden Zeitplan, Datenqualität und Betrieb.
- **Identifizierbarkeit:** Gilt für jede im MVP vereinbarte Anbindung, beispielsweise zur Übernahme von Raumdaten oder zur Synchronisierung von Belegungen. Sind keine Anbindungen vereinbart, gilt keine externe Schnittstelle als MVP-Umfang.
- **Überprüfbarkeit:** Die freigegebene Schnittstellenbeschreibung wird gegen alle tatsächlich implementierten Anbindungen geprüft. Die Anforderung ist erfüllt, wenn jede Anbindung vollständig beschrieben und freigegeben ist oder der MVP nachweislich keine externe Anbindung enthält.

### INT-02 – Korrekte Datenübertragung

**Anforderung:** Für jede freigegebene Schnittstelle muss der MVP die vereinbarten Raum- und Belegungsdaten im dokumentierten Format übertragen oder verarbeiten und fehlerhafte beziehungsweise unvollständige Übertragungen erkennbar melden, ohne sie als erfolgreich zu behandeln.

- **Relevanz:** Falsch oder unbemerkt unvollständig übertragene Daten können zu falschen Verfügbarkeitsanzeigen oder widersprüchlichen Reservierungen führen.
- **Identifizierbarkeit:** Gilt für die in INT-01 dokumentierten Datenelemente, Formate und Fehlerfälle jeder implementierten Schnittstelle.
- **Überprüfbarkeit:** Für jede Schnittstelle werden gültige, unvollständige und fehlerhafte Testdaten ausgetauscht. Die Anforderung ist erfüllt, wenn gültige Daten gemäß Schnittstellenbeschreibung übernommen werden und fehlerhafte oder unvollständige Daten als Fehler gemeldet werden, ohne als erfolgreiche Übertragung oder gültiger Datenstand ausgewiesen zu werden.
