

## Classe: VotingReference 


_Référence abrégée à un vote (eCH-0293 Voting) avec sa désignation ainsi que sa date et son heure au moment de la liaison. Le nombre de voix et les voix individuelles ne sont pas repris ici ; ils restent dans eCH-0293. Le vote référencé est désigné par `local_id` ou `global_uri` ; au moins l'un des deux est requis._




<div data-search-exclude markdown="1">




### Attributs

| Nom | Cardinalité et plage | Description |
|------------------------|----------------------|------------------------------------------------------|
| local_id | 0..1 <br/> [String](String.md) | Identifiant local de l'entité référencée. Il est résolu au sein de la même livraison. <br/><br/>Héritage : [HasReferenceIdentification](HasReferenceIdentification.md) |
| global_uri | 0..1 <br/> [Uriorcurie](Uriorcurie.md) | L'URI unique et globalement valide de l'entité référencée. Contrairement à un local_id, elle est également résoluble au-delà de la livraison. <br/><br/>Héritage : [HasReferenceIdentification](HasReferenceIdentification.md) |
| wikidata_uri | 0..1 <br/> [Uriorcurie](Uriorcurie.md) | Une URI qui renvoie à une entité Wikidata, p. ex. http://www.wikidata.org/entity/Q813067 pour Beat Jans. <br/><br/>Héritage : [HasReferenceIdentification](HasReferenceIdentification.md) |
| label | 0..1 <br/> [String](String.md) | Désignation abrégée de l'événement référencé au moment de la liaison (p. ex. numéro et titre du point de l'ordre du jour, objet du vote, orateur ou oratrice). <br/><br/>Héritage : [IsEventReference](IsEventReference.md) |
| datetime_actual | 1 <br/> [Datetime](Datetime.md) | Date et heure auxquelles l'événement référencé a effectivement eu lieu (pour les séances et les points de l'ordre du jour : leur début effectif). Obligatoire, afin qu'une référence puisse être située dans le temps et triée sans devoir la résoudre. <br/><br/>Héritage : [IsEventReference](IsEventReference.md) |

##### Contraintes


Au moins l'un des champs suivants doit être renseigné :

- [local_id](local_id.md)
- [global_uri](global_uri.md)



























</div>