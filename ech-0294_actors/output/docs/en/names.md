---
search:
  boost: 5.0
---

# Slot: names 


_Names of the person with type and value. `names` allows the name to be recorded in structured form and specifies the display name (`label`) in detail: it records the known name variants that are verified. The `label`, by contrast, is simply the commonly used name for everyday use._




<div data-search-exclude markdown="1">



URI: [act:name](https://ld.ech.ch/schema/0294/actors/name)
<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Person](Person.md) | A person with identifiers, names, addresses, citizenships, and occupations |  no  |






## Properties

### Type and Range

| Property | Value |
| --- | --- |
| Range | [Name](Name.md) |
| Domain Of | [Person](Person.md) |
| Slot URI | [act:name](https://ld.ech.ch/schema/0294/actors/name) |

### Cardinality and Requirements

| Property | Value |
| --- | --- |
| Multivalued | Yes |












## LinkML Source

<details>
```yaml
name: names
annotations:
  description_de:
    tag: description_de
    value: 'Namen der Person mit Typ und Wert. `names` ermöglicht die strukturierte
      Erfassung des Namens und präzisiert den Anzeigenamen (`label`): Erfasst werden
      die bekannten Namensvarianten, die gesichert sind. Das `label` hingegen ist
      schlicht der geläufige Name für den Gebrauch.

      '
  description_fr:
    tag: description_fr
    value: 'Noms de la personne avec type et valeur. `names` permet de saisir le nom
      de manière structurée et précise le nom d''affichage (`label`) : on y consigne
      les variantes de nom connues et attestées. Le `label`, en revanche, est simplement
      le nom courant destiné à l''usage.

      '
description: 'Names of the person with type and value. `names` allows the name to
  be recorded in structured form and specifies the display name (`label`) in detail:
  it records the known name variants that are verified. The `label`, by contrast,
  is simply the commonly used name for everyday use.

  '
from_schema: https://ld.ech.ch/schema/0294/actors
rank: 1000
slot_uri: act:name
domain_of:
- Person
range: Name
multivalued: true
inlined: true
inlined_as_list: true

```
</details></div>