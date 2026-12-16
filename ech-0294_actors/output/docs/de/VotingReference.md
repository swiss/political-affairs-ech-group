

## Klasse: VotingReference 


_Kurzreferenz auf eine Abstimmung (eCH-0293 Voting) mit Bezeichnung sowie Datum und Uhrzeit zum Zeitpunkt der Verknüpfung. Stimmenzahlen und Einzelstimmen werden hier nicht wiederholt; sie bleiben in eCH-0293. Die referenzierte Abstimmung wird über `local_id` oder `global_uri` bezeichnet; mindestens eines von beiden ist erforderlich._




<div data-search-exclude markdown="1">




### Attribute

| Name | Kardinalität und Wertebereich | Beschreibung |
|------------------------|----------------------|------------------------------------------------------|
| local_id | 0..1 <br/> [String](String.md) | Lokaler Identifikator der referenzierten Entität. Er wird innerhalb derselben Lieferung aufgelöst. <br/><br/>Vererbung: [HasReferenceIdentification](HasReferenceIdentification.md) |
| global_uri | 0..1 <br/> [Uriorcurie](Uriorcurie.md) | Die eindeutige, global gültige URI der referenzierten Entität. Im Unterschied zu einer local_id ist sie auch über die Lieferung hinaus auflösbar. <br/><br/>Vererbung: [HasReferenceIdentification](HasReferenceIdentification.md) |
| wikidata_uri | 0..1 <br/> [Uriorcurie](Uriorcurie.md) | Eine URI, die auf eine Wikidata-Entität verweist, z.B. http://www.wikidata.org/entity/Q813067 für Beat Jans. <br/><br/>Vererbung: [HasReferenceIdentification](HasReferenceIdentification.md) |
| label | 0..1 <br/> [String](String.md) | Kurzbezeichnung des referenzierten Ereignisses zum Zeitpunkt der Verknüpfung (z.B. Traktandennummer und Titel, Abstimmungsgegenstand, sprechende Person). <br/><br/>Vererbung: [IsEventReference](IsEventReference.md) |
| datetime_actual | 1 <br/> [Datetime](Datetime.md) | Datum und Uhrzeit, zu denen das referenzierte Ereignis tatsächlich stattfand (bei Sitzungen und Traktanden: deren tatsächlicher Beginn). Obligatorisch, damit eine Referenz ohne Auflösen zeitlich eingeordnet und sortiert werden kann. <br/><br/>Vererbung: [IsEventReference](IsEventReference.md) |

##### Einschränkungen


Mindestens eines der folgenden Felder muss gesetzt sein:

- [local_id](local_id.md)
- [global_uri](global_uri.md)



























</div>