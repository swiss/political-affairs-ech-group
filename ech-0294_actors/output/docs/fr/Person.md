

## Classe: Person 


_Une personne avec des identifiants, des noms, des adresses, des nationalités et des professions._




<div data-search-exclude markdown="1">




### Attributs

| Nom | Cardinalité et plage | Description |
|------------------------|----------------------|------------------------------------------------------|
| local_id | 0..1 <br/> [String](String.md) | Identifiant local. Par exemple, un UUID issu du système d'information du conseil. <br/><br/>Héritage : [HasIdentification](HasIdentification.md) |
| global_uri | 1 <br/> [Uriorcurie](Uriorcurie.md) | Une URI unique et globalement valide pour l'entité. <br/><br/>Héritage : [HasIdentification](HasIdentification.md) |
| wikidata_uri | 0..1 <br/> [Uriorcurie](Uriorcurie.md) | Une URI qui renvoie à une entité Wikidata, par ex. http://www.wikidata.org/entity/Q813067 pour Beat Jans. <br/><br/>Héritage : [HasIdentification](HasIdentification.md) |
| label | 1 <br/> [String](String.md) | Nom d'affichage court et obligatoire permettant d'identifier la personne au sein de l'organisation (p. ex. avec l'ajout de l'année de naissance afin de distinguer des personnes portant le même nom). Il sert avant tout de nom affiché dans les systèmes, sur les sites web et dans les documents. Recommandé : PersonOfficialName combiné avec PersonCallFirstName.  |
| label_long | 0..1 <br/> [String](String.md) | Nom d'affichage long et facultatif comprenant les titres académiques et le nom officiel complet (p. ex. « Dr. Maria Muster-Beispiel »).  |
| birth_year | 0..1 <br/> [Integer](Integer.md) | Année de naissance. À utiliser uniquement lorsqu'aucune `birthDate` complète n'est disponible.  |
| birth_date | 0..1 <br/> [Date](Date.md) | Date de naissance exacte si disponible et publique. Ce champ prime sur le champ `birthYear`.  |
| death_date | 0..1 <br/> [Date](Date.md) | Date de décès exacte.  |
| picture | 0..1 <br/> [Uri](Uri.md) | Lien vers une image (de préférence : PNG, puis JPG, puis GIF).  |
| names | * <br/> [Name](Name.md) | Noms de la personne avec type et valeur. `names` permet de saisir le nom de manière structurée et précise le nom d'affichage (`label`) : on y consigne les variantes de nom connues et attestées. Le `label`, en revanche, est simplement le nom courant destiné à l'usage.  |
| addresses | * <br/> [Address](Address.md) | Adresses avec type (privée, professionnelle, locale).  |
| language_proficiencies | * <br/> [LanguageProficiency](LanguageProficiency.md) | Compétences linguistiques de la personne.  |
| citizenships | * <br/> [Citizenship](Citizenship.md) | Nationalités de la personne.  |
| genders | * <br/> [Gender](Gender.md) | Sexe de la personne. Plusieurs entrées sont possibles, car le sexe peut être saisi plusieurs fois au fil du temps ; pour une période donnée, une seule entrée doit toutefois être valable.  |
| occupations | * <br/> [Occupation](Occupation.md) | Métiers ou professions de la personne.  |
| trainings | * <br/> [Training](Training.md) | Formations ou éducations de la personne. Directive : n'indiquer en principe que la qualification la plus élevée obtenue.  |
| contacts | * <br/> [Contact](Contact.md) | Informations de contact (e-mail, site web, réseaux sociaux). Directive : l'e-mail est quasi obligatoire et devrait toujours être fourni lorsqu'il est disponible.  |
| interest_links | * <br/> [InterestLink](InterestLink.md) | Collection de liens d'intérêts.  |
| date_created | 0..1 <br/> [Date](Date.md) | La date à laquelle une entité a été créée. <br/><br/>Héritage : [HasCreationModificationDates](HasCreationModificationDates.md) |
| datetime_created | 0..1 <br/> [Datetime](Datetime.md) | La date et l'heure auxquelles une entité a été créée. <br/><br/>Héritage : [HasCreationModificationDates](HasCreationModificationDates.md) |
| date_modified | 0..1 <br/> [Date](Date.md) | La date à laquelle une entité a été modifiée pour la dernière fois. <br/><br/>Héritage : [HasCreationModificationDates](HasCreationModificationDates.md) |
| datetime_modified | 0..1 <br/> [Datetime](Datetime.md) | La date et l'heure auxquelles une entité a été modifiée pour la dernière fois. <br/><br/>Héritage : [HasCreationModificationDates](HasCreationModificationDates.md) |





### Utilisations

| Utilisé par | Dans le slot | Rôle | Élément |
| ---  | --- | --- | --- |
| [Container](Container.md) | [persons](persons.md) | range | [Person](Person.md) |














### Exemples
#### Exemple Person : Telling apart persons with identical names via the label second person

```yaml
persons:
- local_id: '6370'
  global_uri: https://www.ur.ch/behoerdenmitglieder/6370
  label: Alois Arnold (1965)
  birth_year: 1965
  names:
  - name_type: PersonFirstName
    value: Alois
  - name_type: PersonOfficialName
    value: Arnold

```
#### Exemple Person : Telling apart persons with identical names via the label

```yaml
persons:
- local_id: '6447'
  global_uri: https://www.ur.ch/behoerdenmitglieder/6447
  label: Alois Arnold (1981)
  birth_year: 1981
  names:
  - name_type: PersonFirstName
    value: Alois
  - name_type: PersonOfficialName
    value: Arnold

```
#### Exemple Person : Name variant alongside the official double name

```yaml
persons:
- local_id: '280958'
  global_uri: https://parlament.winterthur.ch/behoerdenmitglieder/280958
  label: Cristina Bozzi-Brunel
  names:
  - name_type: PersonFirstName
    value: Cristina
  - name_type: PersonOfficialName
    value: Bozzi-Brunel
  - name_type: PersonOriginalName
    value: Brunel

```
#### Exemple Person : Call name differing from the official first name

```yaml
persons:
- local_id: '1269'
  global_uri: >-
    https://www4.ti.ch/poteri/gc/parlamento/composizione-del-parlamento/composizione-nelle-ultime-legislature/dettaglio-deputati/?user_gcparlamento_pi3%5BcanID%5D=1269
  label: Gerri Beretta-Piccoli
  names:
  - name_type: PersonFirstName
    value: Fausto
  - name_type: PersonCallFirstName
    value: Gerri
  - name_type: PersonOfficialName
    value: Beretta-Piccoli

```
#### Exemple Person : Fully recorded person

```yaml
persons:
- local_id: '4032'
  global_uri: https://www.admin.ch/de/beat-jans
  wikidata_uri: http://www.wikidata.org/entity/Q813067
  label: Beat Jans
  label_long: Beat Jans, dipl. nat. ETH
  birth_year: 1964
  birth_date: '1964-07-12'
  picture: https://commons.wikimedia.org/wiki/File:Beat_Jans_(2026)_(cropped).jpg
  names:
  - name_type: PersonFirstName
    value: Beat
  - name_type: PersonOfficialName
    value: Jans
    valid_from: '1964-07-12'
  addresses:
  - address_type: businessAddress
    postal_locality: Basel-Stadt
  language_proficiencies:
  - language: de
    is_correspondence: true
    is_native: true
  citizenships:
  - country: CH
    valid_from: '1964-07-12'
  genders:
  - gender_code: male
    valid_from: '1964-07-12'
  occupations:
  - label:
    - value: Politiker
      language: de
    - value: Politicien
      language: fr
    valid_from: '1964-01-01'
    is_active: true
  trainings:
  - training_type: '3223'
    value: dipl. nat. ETH
  contacts:
  - contact_type: email
    value: beat.jans@admin.ch
  - contact_type: contact_website
    value: http://www.beat-jans.ch

```
#### Exemple Person : Non-binary gender entry with occupation and training

```yaml
persons:
- local_id: 72c7232be92944e3876f3b6723824ff9
  global_uri: >-
    https://stadtrat.bern.ch/de/mitglieder/detail.php?gid=72c7232be92944e3876f3b6723824ff9
  label: Sofia Fisch
  birth_year: 1996
  names:
  - name_type: PersonFirstName
    value: Sofia
  - name_type: PersonOfficialName
    value: Fisch
  genders:
  - gender_code: non_binary
    label: divers
  occupations:
  - label:
    - value: Jurist*in
      language: de
    is_active: true
  trainings:
  - training_type: '3223'
    value: MLaw

```






</div>