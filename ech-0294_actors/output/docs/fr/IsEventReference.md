

## Classe: IsEventReference 


_Une classe mixin pour les références abrégées à un événement de l'activité parlementaire (eCH-0293) : séance, point de l'ordre du jour, vote ou intervention. Outre l'identification de l'événement référencé, elle ne retient que sa désignation ainsi que sa date et son heure au moment de la liaison. Le contenu de l'événement lui-même (nombre de voix, voix individuelles, texte de l'intervention, etc.) n'est pas repris dans la référence, mais reste dans le standard qui le définit._




<div data-search-exclude markdown="1">




### Attributs

| Nom | Cardinalité et plage | Description |
|------------------------|----------------------|------------------------------------------------------|
| label | 0..1 <br/> [String](String.md) | Désignation abrégée de l'événement référencé au moment de la liaison (p. ex. numéro et titre du point de l'ordre du jour, objet du vote, orateur ou oratrice).  |
| datetime_actual | 1 <br/> [Datetime](Datetime.md) | Date et heure auxquelles l'événement référencé a effectivement eu lieu (pour les séances et les points de l'ordre du jour : leur début effectif). Obligatoire, afin qu'une référence puisse être située dans le temps et triée sans devoir la résoudre.  |



### Utilisation de mixin

[MeetingReference](MeetingReference.md), [AgendaItemReference](AgendaItemReference.md), [VotingReference](VotingReference.md), [SpeechReference](SpeechReference.md)





















</div>