

## Class: VotingReference 


_Lightweight reference to a voting (eCH-0293 Voting) with its label and date and time at time of linking. Vote counts and individual votes are not repeated here; they remain in eCH-0293. The referenced voting is identified by `local_id` or `global_uri`; at least one of the two is required._




<div data-search-exclude markdown="1">




### Attribute

| Name | Cardinality and Range | Description |
|------------------------|----------------------|------------------------------------------------------|
| local_id | 0..1 <br/> [String](String.md) | Local identifier of the referenced entity. It is resolved within the same delivery. <br/><br/>Inheritance: [HasReferenceIdentification](HasReferenceIdentification.md) |
| global_uri | 0..1 <br/> [Uriorcurie](Uriorcurie.md) | The unique, globally valid URI of the referenced entity. Unlike a local_id it also resolves beyond the delivery. <br/><br/>Inheritance: [HasReferenceIdentification](HasReferenceIdentification.md) |
| wikidata_uri | 0..1 <br/> [Uriorcurie](Uriorcurie.md) | A URI that refers to a Wikidata entity, e.g. http://www.wikidata.org/entity/Q813067 for Beat Jans. <br/><br/>Inheritance: [HasReferenceIdentification](HasReferenceIdentification.md) |
| label | 0..1 <br/> [String](String.md) | Short designation of the referenced event at time of linking (e.g. agenda item number and title, subject of the voting, speaker). <br/><br/>Inheritance: [IsEventReference](IsEventReference.md) |
| datetime_actual | 1 <br/> [Datetime](Datetime.md) | Date and time at which the referenced event actually took place (for meetings and agenda items: their actual begin). Mandatory, so that a reference can be placed in time and ordered without resolving it. <br/><br/>Inheritance: [IsEventReference](IsEventReference.md) |

##### Constraints


At least one of the following must be set:

- [local_id](local_id.md)
- [global_uri](global_uri.md)



























</div>