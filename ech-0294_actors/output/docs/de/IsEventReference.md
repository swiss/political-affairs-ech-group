

## Klasse: IsEventReference 


_Eine Mixin-Klasse für Kurzreferenzen auf ein Ereignis des Ratsbetriebs (eCH-0293): Sitzung, Traktandum, Abstimmung oder Wortmeldung. Neben der Identifikation des referenzierten Ereignisses hält sie nur dessen Bezeichnung sowie Datum und Uhrzeit zum Zeitpunkt der Verknüpfung fest. Der Inhalt des Ereignisses selbst (Stimmenzahlen, Einzelstimmen, Redetext usw.) wird in der Referenz nicht wiederholt, sondern bleibt in dem Standard, der ihn definiert._




<div data-search-exclude markdown="1">




### Attribute

| Name | Kardinalität und Wertebereich | Beschreibung |
|------------------------|----------------------|------------------------------------------------------|
| label | 0..1 <br/> [String](String.md) | Kurzbezeichnung des referenzierten Ereignisses zum Zeitpunkt der Verknüpfung (z.B. Traktandennummer und Titel, Abstimmungsgegenstand, sprechende Person).  |
| datetime_actual | 1 <br/> [Datetime](Datetime.md) | Datum und Uhrzeit, zu denen das referenzierte Ereignis tatsächlich stattfand (bei Sitzungen und Traktanden: deren tatsächlicher Beginn). Obligatorisch, damit eine Referenz ohne Auflösen zeitlich eingeordnet und sortiert werden kann.  |



### Mixin-Verwendung

[MeetingReference](MeetingReference.md), [AgendaItemReference](AgendaItemReference.md), [VotingReference](VotingReference.md), [SpeechReference](SpeechReference.md)





















</div>