---
search:
  boost: 5.0
---

# Slot: genders 


_Geschlecht der Person. Mehrere Einträge sind möglich, weil das Geschlecht über die Zeit mehrfach erfasst werden kann; pro Zeitraum darf aber nur ein Eintrag gültig sein._




<div data-search-exclude markdown="1">



URI: [act:gender](https://ld.ech.ch/schema/0294/actors/gender)
<!-- no inheritance hierarchy -->





## Anwendbare Klassen

| Name | Beschreibung | Ändert Slot |
| --- | --- | --- |
| [Person](Person.md) | Eine Person mit Identifikatoren, Namen, Adressen, Staatsbürgerschaften und Be... |  no  |






## Eigenschaften

### Typ und Wertebereich

| Eigenschaft | Wert |
| --- | --- |
| Wertebereich | [Gender](Gender.md) |
| Domäne von | [Person](Person.md) |
| Slot-URI | [act:gender](https://ld.ech.ch/schema/0294/actors/gender) |

### Kardinalität und Anforderungen

| Eigenschaft | Wert |
| --- | --- |
| Mehrwertig | Yes |












## LinkML-Quelle

<details>
```yaml
name: genders
annotations:
  description_de:
    tag: description_de
    value: 'Geschlecht der Person. Mehrere Einträge sind möglich, weil das Geschlecht
      über die Zeit mehrfach erfasst werden kann; pro Zeitraum darf aber nur ein Eintrag
      gültig sein.

      '
  description_fr:
    tag: description_fr
    value: 'Sexe de la personne. Plusieurs entrées sont possibles, car le sexe peut
      être saisi plusieurs fois au fil du temps ; pour une période donnée, une seule
      entrée doit toutefois être valable.

      '
description: 'Geschlecht der Person. Mehrere Einträge sind möglich, weil das Geschlecht
  über die Zeit mehrfach erfasst werden kann; pro Zeitraum darf aber nur ein Eintrag
  gültig sein.

  '
from_schema: https://ld.ech.ch/schema/0294/actors
rank: 1000
slot_uri: act:gender
domain_of:
- Person
range: Gender
multivalued: true
inlined: true
inlined_as_list: true

```
</details></div>