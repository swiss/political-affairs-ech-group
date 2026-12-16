---
search:
  boost: 5.0
---

# Slot: wikidata_uri 


_A URI that refers to a Wikidata entity, e.g. http://www.wikidata.org/entity/Q813067 for Beat Jans._




<div data-search-exclude markdown="1">



URI: [mcm:wikidataUri](https://ld.ech.ch/schema/0292/meta-common/wikidataUri)
<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [HasIdentification](HasIdentification.md) | A mixin class that provides slots for the identification of an entity |  no  |
| [IsProcessStep](IsProcessStep.md) | A mixin class for a single step in a multi-stage process (e |  no  |
| [Container](Container.md) | Container for the records of public council operations: legislatures, session... |  no  |
| [Legislature](Legislature.md) | Term of office of a parliament as a legislative assembly |  no  |
| [Session](Session.md) | A session: a contiguous period of sittings within a legislature |  no  |
| [Meeting](Meeting.md) | The individual sitting of a body — the level at which agenda items are delibe... |  no  |
| [AgendaItem](AgendaItem.md) | An agenda item of a meeting as planned beforehand |  no  |
| [Protocol](Protocol.md) | The minutes of a meeting, recorded after the meeting and kept exactly once pe... |  no  |
| [ProtocolItem](ProtocolItem.md) | An agenda item as actually recorded in the protocol |  no  |
| [Voting](Voting.md) | A voting on a substantive question: the subject (question), the procedure, th... |  no  |
| [IndividualVote](IndividualVote.md) | The vote cast by an individual member in a voting |  no  |
| [Election](Election.md) | An election in which a parliamentary body appoints one or several persons to ... |  no  |
| [Attendance](Attendance.md) | Aggregated attendance record for a meeting (number of members present, absent... |  no  |
| [IndividualAttendance](IndividualAttendance.md) | Individual attendance record for a specific person at a meeting (linked via t... |  no  |
| [Speech](Speech.md) | A speech or statement made during a meeting (also called Votum or speaker seg... |  no  |
| [TextSegment](TextSegment.md) | A text segment such as cross-references or subtitles |  no  |
| [Motion](Motion.md) | A formal proposal submitted during the proceedings, such as an amendment to a... |  no  |
| [Media](Media.md) | Media files or documents (including protocols in PDF/HTML/WORD or links to au... |  no  |
| [HasReferenceIdentification](HasReferenceIdentification.md) | A mixin class that provides the slots with which a reference names the entity... |  no  |
| [PersonReference](PersonReference.md) | Lightweight reference to a person with key identification data at time of lin... |  no  |
| [GroupReference](GroupReference.md) | Lightweight reference to a group with key identification data at time of link... |  no  |
| [MeetingReference](MeetingReference.md) | Lightweight reference to a meeting (eCH-0293 Meeting) with its label and date... |  no  |
| [AgendaItemReference](AgendaItemReference.md) | Lightweight reference to an agenda item (eCH-0293 AgendaItem or ProtocolItem)... |  no  |
| [VotingReference](VotingReference.md) | Lightweight reference to a voting (eCH-0293 Voting) with its label and date a... |  no  |
| [SpeechReference](SpeechReference.md) | Lightweight reference to a speech (eCH-0293 Speech) with its label and date a... |  no  |
| [Work](Work.md) | FRBR Work: the abstract document as such, independent of a concrete language ... |  no  |
| [Expression](Expression.md) | FRBR Expression: a concrete language version of a Work |  no  |
| [Manifestation](Manifestation.md) | FRBR Manifestation: a concrete file format of an Expression, addressable via ... |  no  |
| [WorkContainer](WorkContainer.md) | Container for the documents (FRBR Works) of this schema |  no  |






## Properties

### Type and Range

| Property | Value |
| --- | --- |
| Range | [Uriorcurie](Uriorcurie.md) |
| Domain Of | [HasIdentification](HasIdentification.md), [HasReferenceIdentification](HasReferenceIdentification.md), [IsProcessStep](IsProcessStep.md) |
| Slot URI | [mcm:wikidataUri](https://ld.ech.ch/schema/0292/meta-common/wikidataUri) |

### Cardinality and Requirements

| Property | Value |
| --- | --- |












## LinkML Source

<details>
```yaml
name: wikidata_uri
annotations:
  description_de:
    tag: description_de
    value: 'Eine URI, die auf eine Wikidata-Entität verweist, z.B. http://www.wikidata.org/entity/Q813067
      für Beat Jans.

      '
  description_fr:
    tag: description_fr
    value: 'Une URI qui renvoie à une entité Wikidata, par ex. http://www.wikidata.org/entity/Q813067
      pour Beat Jans.

      '
description: 'A URI that refers to a Wikidata entity, e.g. http://www.wikidata.org/entity/Q813067
  for Beat Jans.

  '
from_schema: https://ch.paf.link/schema/operations
rank: 1000
slot_uri: mcm:wikidataUri
domain_of:
- HasIdentification
- HasReferenceIdentification
- IsProcessStep
range: uriorcurie

```
</details></div>