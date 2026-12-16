---
search:
  boost: 5.0
---

# Slot: label 


_Möglichkeit bei einer strukturierten Information, ein Label zu vergeben (bspw. Anzeigename, Anstellung, etc.)._




<div data-search-exclude markdown="1">



URI: [mcm:label](https://ld.ech.ch/schema/0292/meta-common/label)
<!-- no inheritance hierarchy -->





## Anwendbare Klassen

| Name | Beschreibung | Ändert Slot |
| --- | --- | --- |
| [TotalOther](TotalOther.md) | Stimmenzahl für eine Option einer Auswahlabstimmung |  no  |
| [PersonReference](PersonReference.md) | Kurzreferenz auf eine Person mit den wichtigsten Identifikationsmerkmalen zum... |  yes  |
| [GroupReference](GroupReference.md) | Kurzreferenz auf eine Gruppe mit den wichtigsten Identifikationsmerkmalen zum... |  no  |
| [IsEventReference](IsEventReference.md) | Eine Mixin-Klasse für Kurzreferenzen auf ein Ereignis des Ratsbetriebs (eCH-0... |  yes  |
| [MeetingReference](MeetingReference.md) | Kurzreferenz auf eine Sitzung (eCH-0293 Meeting) mit Bezeichnung sowie Datum ... |  no  |
| [AgendaItemReference](AgendaItemReference.md) | Kurzreferenz auf ein Traktandum (eCH-0293 AgendaItem oder ProtocolItem) mit B... |  no  |
| [VotingReference](VotingReference.md) | Kurzreferenz auf eine Abstimmung (eCH-0293 Voting) mit Bezeichnung sowie Datu... |  no  |
| [SpeechReference](SpeechReference.md) | Kurzreferenz auf eine Wortmeldung (eCH-0293 Speech) mit Bezeichnung sowie Dat... |  no  |






## Eigenschaften

### Typ und Wertebereich

| Eigenschaft | Wert |
| --- | --- |
| Wertebereich | [String](String.md) |
| Domäne von | [TotalOther](TotalOther.md), [PersonReference](PersonReference.md), [GroupReference](GroupReference.md), [IsEventReference](IsEventReference.md) |
| Slot-URI | [mcm:label](https://ld.ech.ch/schema/0292/meta-common/label) |

### Kardinalität und Anforderungen

| Eigenschaft | Wert |
| --- | --- |












## LinkML-Quelle

<details>
```yaml
name: label
annotations:
  description_de:
    tag: description_de
    value: 'Möglichkeit bei einer strukturierten Information, ein Label zu vergeben
      (bspw. Anzeigename, Anstellung, etc.).

      '
  description_fr:
    tag: description_fr
    value: 'Attribuer un label à une information structurée (par ex. nom d''affichage,
      poste, etc.).

      '
description: 'Möglichkeit bei einer strukturierten Information, ein Label zu vergeben
  (bspw. Anzeigename, Anstellung, etc.).

  '
from_schema: https://ch.paf.link/schema/operations
rank: 1000
slot_uri: mcm:label
domain_of:
- TotalOther
- PersonReference
- GroupReference
- IsEventReference
range: string

```
</details></div>