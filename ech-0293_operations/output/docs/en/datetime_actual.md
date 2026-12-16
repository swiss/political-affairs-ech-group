---
search:
  boost: 5.0
---

# Slot: datetime_actual 


_The actual date and time of an instantaneous event or occurrence (without time duration)._




<div data-search-exclude markdown="1">



URI: [mcm:datetimeActual](https://ld.ech.ch/schema/0292/meta-common/datetimeActual)
<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [IsInstantaneousEvent](IsInstantaneousEvent.md) | A mixin class that provides slots for modeling instantaneous events or occurr... |  no  |
| [IsEventReference](IsEventReference.md) | A mixin class for lightweight references to an event of parliamentary operati... |  yes  |
| [MeetingReference](MeetingReference.md) | Lightweight reference to a meeting (eCH-0293 Meeting) with its label and date... |  no  |
| [AgendaItemReference](AgendaItemReference.md) | Lightweight reference to an agenda item (eCH-0293 AgendaItem or ProtocolItem)... |  no  |
| [VotingReference](VotingReference.md) | Lightweight reference to a voting (eCH-0293 Voting) with its label and date a... |  no  |
| [SpeechReference](SpeechReference.md) | Lightweight reference to a speech (eCH-0293 Speech) with its label and date a... |  no  |






## Properties

### Type and Range

| Property | Value |
| --- | --- |
| Range | [Datetime](Datetime.md) |
| Domain Of | [IsInstantaneousEvent](IsInstantaneousEvent.md), [IsEventReference](IsEventReference.md) |
| Slot URI | [mcm:datetimeActual](https://ld.ech.ch/schema/0292/meta-common/datetimeActual) |

### Cardinality and Requirements

| Property | Value |
| --- | --- |












## LinkML Source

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
description: 'The actual date and time of an instantaneous event or occurrence (without
  time duration).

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