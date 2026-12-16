---
search:
  boost: 5.0
---

# Slot: datetime_actual 


_La date et l'heure effectives d'un événement ou d'une occurrence instantané (sans durée)._




<div data-search-exclude markdown="1">



URI: [mcm:datetimeActual](https://ld.ech.ch/schema/0292/meta-common/datetimeActual)
<!-- no inheritance hierarchy -->





## Classes applicables

| Nom | Description | Modifie le slot |
| --- | --- | --- |
| [IsInstantaneousEvent](IsInstantaneousEvent.md) | Une classe mixin qui fournit des slots pour modéliser des événements ou occur... |  no  |
| [IsEventReference](IsEventReference.md) | Une classe mixin pour les références abrégées à un événement de l'activité pa... |  yes  |
| [MeetingReference](MeetingReference.md) | Référence abrégée à une séance (eCH-0293 Meeting) avec sa désignation ainsi q... |  no  |
| [AgendaItemReference](AgendaItemReference.md) | Référence abrégée à un point de l'ordre du jour (eCH-0293 AgendaItem ou Proto... |  no  |
| [VotingReference](VotingReference.md) | Référence abrégée à un vote (eCH-0293 Voting) avec sa désignation ainsi que s... |  no  |
| [SpeechReference](SpeechReference.md) | Référence abrégée à une intervention (eCH-0293 Speech) avec sa désignation ai... |  no  |






## Propriétés

### Type et plage

| Propriété | Valeur |
| --- | --- |
| Plage | [Datetime](Datetime.md) |
| Domaine de | [IsInstantaneousEvent](IsInstantaneousEvent.md), [IsEventReference](IsEventReference.md) |
| URI du slot | [mcm:datetimeActual](https://ld.ech.ch/schema/0292/meta-common/datetimeActual) |

### Cardinalité et exigences

| Propriété | Valeur |
| --- | --- |












## Source LinkML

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
description: 'La date et l''heure effectives d''un événement ou d''une occurrence
  instantané (sans durée).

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