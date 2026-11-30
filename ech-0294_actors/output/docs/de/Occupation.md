

## Klasse: Occupation 


_Beruf oder Tätigkeit einer Person mit Angabe eines Labels, eines ISCO-19 Codes, ob die Tätigkeit bezahlt ist, und der zeitlichen Gültigkeit._




<div data-search-exclude markdown="1">




### Attribute

| Name | Kardinalität und Wertebereich | Beschreibung |
|------------------------|----------------------|------------------------------------------------------|
| is_paid | 0..1 <br/> [Boolean](Boolean.md) | Gibt an, ob die Tätigkeit bezahlt ist.  |
| occupation_code | 0..1 <br/> [String](String.md) | ISCO-19 Code der Tätigkeit.  |
| label | * <br/> [MultilingualValue](MultilingualValue.md) | Bezeichnung des Berufs oder der Tätigkeit mit der Sprache, in der sie publiziert wird. Wird die Bezeichnung in mehreren Sprachen publiziert, wird pro Sprache ein Eintrag erfasst.  |
| organization_uid | 0..1 <br/> [String](String.md) | UID der Organisation aus dem eidgenössischen UID-Register (uid.admin.ch), im Austauschformat von eCH-0108: CHE gefolgt von neun Ziffern, ohne Trennzeichen (z.B. CHE106063525). Die letzte Ziffer ist eine Prüfziffer nach Modulo 11. Die punktierte Form CHE-106.063.525 ist die Darstellung von uid.admin.ch und wird hier nicht erfasst.  |
| organization_name | * <br/> [MultilingualValue](MultilingualValue.md) | Name der Organisation oder des Unternehmens mit der Sprache, in der er publiziert wird. Zweisprachige Register führen den Namen in beiden Sprachen; erfasst wird pro Sprache ein Eintrag.  |
| valid_from | 0..1 <br/> [Date](Date.md) | Das Datum, ab dem die Information gültig ist. <br/><br/>Vererbung: [HasTemporalValidity](HasTemporalValidity.md) |
| valid_through | 0..1 <br/> [Date](Date.md) | Das Datum, bis und mit dem die Information gültig ist. <br/><br/>Vererbung: [HasTemporalValidity](HasTemporalValidity.md) |
| is_active | 0..1 <br/> [Boolean](Boolean.md) | Gibt an, ob die Information aktuell gültig ist. Kann nützlich sein, wenn diese Information explizit vorhanden ist. <br/><br/>Vererbung: [HasTemporalValidity](HasTemporalValidity.md) |

##### Einschränkungen


Mindestens eines der folgenden Felder muss gesetzt sein:

- [occupation_code](occupation_code.md)
- [label](label.md)










### Verwendungen

| Verwendet von | Im Slot | Rolle | Element |
| ---  | --- | --- | --- |
| [Person](Person.md) | [occupations](occupations.md) | range | [Occupation](Occupation.md) |














### Beispiele
#### Beispiel Occupation: swiss politicians Sofia Fisch Juristin

```yaml
occupations:
- label:
  - value: Jurist*in
    language: de
  is_active: true

```
#### Beispiel Occupation: swiss politicians Beat Jans Politiker

```yaml
occupations:
- label:
  - value: Politiker
    language: de
  - value: Politicien
    language: fr
  valid_from: '1964-01-01'
  is_active: true

```






</div>