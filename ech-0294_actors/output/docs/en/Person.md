

## Class: Person 


_A person with identifiers, names, addresses, citizenships, and occupations._




<div data-search-exclude markdown="1">




### Attribute

| Name | Cardinality and Range | Description |
|------------------------|----------------------|------------------------------------------------------|
| local_id | 0..1 <br/> [String](String.md) | Local identifier. For example, a UUID from the council information system. <br/><br/>Inheritance: [HasIdentification](HasIdentification.md) |
| global_uri | 1 <br/> [Uriorcurie](Uriorcurie.md) | A unique, globally valid URI for the entity. <br/><br/>Inheritance: [HasIdentification](HasIdentification.md) |
| wikidata_uri | 0..1 <br/> [Uriorcurie](Uriorcurie.md) | A URI that refers to a Wikidata entity, e.g. http://www.wikidata.org/entity/Q813067 for Beat Jans. <br/><br/>Inheritance: [HasIdentification](HasIdentification.md) |
| label | 1 <br/> [String](String.md) | Mandatory short display name to identify the person within the organisation (e.g. with added birth year to distinguish persons with the same name). It is primarily the name shown in systems, on websites and in documents. Preferred: PersonOfficialName combined with PersonCallFirstName.  |
| label_long | 0..1 <br/> [String](String.md) | Optional long display name including academic titles and full official name (e.g. "Dr. Maria Muster-Beispiel").  |
| birth_year | 0..1 <br/> [Integer](Integer.md) | Year of birth. Only to be used, if there is no full `birthDate` available.  |
| birth_date | 0..1 <br/> [Date](Date.md) | Exact date of birth if available and public. This field has precedence over the field `birthYear`.  |
| death_date | 0..1 <br/> [Date](Date.md) | Exact date of death.  |
| picture | 0..1 <br/> [Uri](Uri.md) | Link to an image (preferred: PNG, then JPG, then GIF).  |
| names | * <br/> [Name](Name.md) | Names of the person with type and value. `names` allows the name to be recorded in structured form and specifies the display name (`label`) in detail: it records the known name variants that are verified. The `label`, by contrast, is simply the commonly used name for everyday use.  |
| addresses | * <br/> [Address](Address.md) | Addresses with type (private, business, local).  |
| language_proficiencies | * <br/> [LanguageProficiency](LanguageProficiency.md) | Language proficiencies of the person.  |
| citizenships | * <br/> [Citizenship](Citizenship.md) | Citizenships of the person.  |
| genders | * <br/> [Gender](Gender.md) | Gender of the person. Several entries are possible because the gender can be recorded more than once over time; for any given period, only one entry shall be valid.  |
| occupations | * <br/> [Occupation](Occupation.md) | Occupations or professions of the person.  |
| trainings | * <br/> [Training](Training.md) | Trainings or educations of the person. Guideline: generally only provide the highest qualification obtained.  |
| contacts | * <br/> [Contact](Contact.md) | Contact information (email, website, social media). Guideline: email is quasi-mandatory and should always be provided where available.  |
| interest_links | * <br/> [InterestLink](InterestLink.md) | Collection of interest links.  |
| date_created | 0..1 <br/> [Date](Date.md) | The date when an entity was created. <br/><br/>Inheritance: [HasCreationModificationDates](HasCreationModificationDates.md) |
| datetime_created | 0..1 <br/> [Datetime](Datetime.md) | The date and time when an entity was created. <br/><br/>Inheritance: [HasCreationModificationDates](HasCreationModificationDates.md) |
| date_modified | 0..1 <br/> [Date](Date.md) | The date when an entity was last modified. <br/><br/>Inheritance: [HasCreationModificationDates](HasCreationModificationDates.md) |
| datetime_modified | 0..1 <br/> [Datetime](Datetime.md) | The date and time when an entity was last modified. <br/><br/>Inheritance: [HasCreationModificationDates](HasCreationModificationDates.md) |





### Usages

| Used by | In slot | Role | Element |
| ---  | --- | --- | --- |
| [Container](Container.md) | [persons](persons.md) | range | [Person](Person.md) |














### Examples
#### Example Person: Telling apart persons with identical names via the label second person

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
#### Example Person: Telling apart persons with identical names via the label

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
#### Example Person: Name variant alongside the official double name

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
#### Example Person: Call name differing from the official first name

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
#### Example Person: Fully recorded person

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
#### Example Person: Non-binary gender entry with occupation and training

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