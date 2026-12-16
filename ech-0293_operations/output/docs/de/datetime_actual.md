---
search:
  boost: 5.0
---

# Slot: datetime_actual 


_Das tatsächliche Datum und die Uhrzeit eines instantanen Ereignisses oder Vorkommnissen (ohne Zeitdauer)._




<div data-search-exclude markdown="1">



URI: [mcm:datetimeActual](https://ld.ech.ch/schema/0292/meta-common/datetimeActual)
<!-- no inheritance hierarchy -->





## Anwendbare Klassen

| Name | Beschreibung | Ändert Slot |
| --- | --- | --- |
| [IsInstantaneousEvent](IsInstantaneousEvent.md) | Eine Mixin-Klasse, die Slots für die Modellierung von instantanen Ereignissen... |  no  |
| [IsEventReference](IsEventReference.md) | Eine Mixin-Klasse für Kurzreferenzen auf ein Ereignis des Ratsbetriebs (eCH-0... |  yes  |
| [MeetingReference](MeetingReference.md) | Kurzreferenz auf eine Sitzung (eCH-0293 Meeting) mit Bezeichnung sowie Datum ... |  no  |
| [AgendaItemReference](AgendaItemReference.md) | Kurzreferenz auf ein Traktandum (eCH-0293 AgendaItem oder ProtocolItem) mit B... |  no  |
| [VotingReference](VotingReference.md) | Kurzreferenz auf eine Abstimmung (eCH-0293 Voting) mit Bezeichnung sowie Datu... |  no  |
| [SpeechReference](SpeechReference.md) | Kurzreferenz auf eine Wortmeldung (eCH-0293 Speech) mit Bezeichnung sowie Dat... |  no  |






## Eigenschaften

### Typ und Wertebereich

| Eigenschaft | Wert |
| --- | --- |
| Wertebereich | [Datetime](Datetime.md) |
| Domäne von | [IsInstantaneousEvent](IsInstantaneousEvent.md), [IsEventReference](IsEventReference.md) |
| Slot-URI | [mcm:datetimeActual](https://ld.ech.ch/schema/0292/meta-common/datetimeActual) |

### Kardinalität und Anforderungen

| Eigenschaft | Wert |
| --- | --- |












## LinkML-Quelle

<details>
```yaml
name: datetime_actual
annotations:
  description_de:
    tag: description_de
    value: 'Das tatsächliche Datum und die Uhrzeit eines instantanen Ereignisses oder
      Vorkommnissen (ohne Zeitdauer).

      '
  description_fr:
    tag: description_fr
    value: 'La date et l''heure effectives d''un événement ou d''une occurrence instantané
      (sans durée).

      '
description: 'Das tatsächliche Datum und die Uhrzeit eines instantanen Ereignisses
  oder Vorkommnissen (ohne Zeitdauer).

  '
from_schema: https://ch.paf.link/schema/operations
rank: 1000
slot_uri: mcm:datetimeActual
domain_of:
- IsInstantaneousEvent
- IsEventReference
range: datetime

```
</details></div>