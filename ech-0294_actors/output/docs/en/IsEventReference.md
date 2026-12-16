

## Class: IsEventReference 


_A mixin class for lightweight references to an event of parliamentary operations (eCH-0293): meeting, agenda item, voting or speech. Besides the identification of the referenced event it holds only its label and its date and time at time of linking. The content of the event itself (vote counts, individual votes, speech text etc.) is not repeated in the reference but remains in the standard that defines it._




<div data-search-exclude markdown="1">




### Attribute

| Name | Cardinality and Range | Description |
|------------------------|----------------------|------------------------------------------------------|
| label | 0..1 <br/> [String](String.md) | Short designation of the referenced event at time of linking (e.g. agenda item number and title, subject of the voting, speaker).  |
| datetime_actual | 1 <br/> [Datetime](Datetime.md) | Date and time at which the referenced event actually took place (for meetings and agenda items: their actual begin). Mandatory, so that a reference can be placed in time and ordered without resolving it.  |



### Mixin Usage

[MeetingReference](MeetingReference.md), [AgendaItemReference](AgendaItemReference.md), [VotingReference](VotingReference.md), [SpeechReference](SpeechReference.md)





















</div>