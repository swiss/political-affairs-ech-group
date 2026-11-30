---
search:
  boost: 5.0
---

# Slot: genders 


_Gender of the person. Several entries are possible because the gender can be recorded more than once over time; for any given period, only one entry shall be valid._




<div data-search-exclude markdown="1">



URI: [act:gender](https://ld.ech.ch/schema/0294/actors/gender)
<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Person](Person.md) | A person with identifiers, names, addresses, citizenships, and occupations |  no  |






## Properties

### Type and Range

| Property | Value |
| --- | --- |
| Range | [Gender](Gender.md) |
| Domain Of | [Person](Person.md) |
| Slot URI | [act:gender](https://ld.ech.ch/schema/0294/actors/gender) |

### Cardinality and Requirements

| Property | Value |
| --- | --- |
| Multivalued | Yes |












## LinkML Source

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
description: 'Gender of the person. Several entries are possible because the gender
  can be recorded more than once over time; for any given period, only one entry shall
  be valid.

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