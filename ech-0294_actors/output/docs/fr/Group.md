

## Classe: Group 


_Un groupe, une organisation ou une collectivité politique (p. ex. parti, commission, parlement, département)._




<div data-search-exclude markdown="1">




### Attributs

| Nom | Cardinalité et plage | Description |
|------------------------|----------------------|------------------------------------------------------|
| local_id | 0..1 <br/> [String](String.md) | Identifiant local. Par exemple, un UUID issu du système d'information du conseil. <br/><br/>Héritage : [HasIdentification](HasIdentification.md) |
| global_uri | 1 <br/> [Uriorcurie](Uriorcurie.md) | Une URI unique et globalement valide pour l'entité. <br/><br/>Héritage : [HasIdentification](HasIdentification.md) |
| wikidata_uri | 0..1 <br/> [Uriorcurie](Uriorcurie.md) | Une URI qui renvoie à une entité Wikidata, par ex. http://www.wikidata.org/entity/Q813067 pour Beat Jans. <br/><br/>Héritage : [HasIdentification](HasIdentification.md) |
| group_type | 1 <br/> [GroupType](GroupType.md) | Type de groupe (p. ex. parti, commission, parlement ou similaire). La désignation et la description exactes du groupe sont fournies via `label`.  |
| label | 1..* <br/> [MultilingualValue](MultilingualValue.md) | Désignation du groupe avec la langue dans laquelle elle est publiée. Lorsqu'un groupe porte officiellement un nom dans plusieurs langues, une entrée est saisie par langue.  |
| abbreviation | * <br/> [MultilingualValue](MultilingualValue.md) | Abréviation (peut être multilingue).  |
| description | * <br/> [MultilingualValue](MultilingualValue.md) | Description de l'entité.  |
| organization_uid | 0..1 <br/> [String](String.md) | IDE de l'organisation issu du registre fédéral IDE (uid.admin.ch), dans le format d'échange d'eCH-0108 : CHE suivi de neuf chiffres, sans séparateurs (p. ex. CHE106063525). Le dernier chiffre est un chiffre de contrôle calculé modulo 11. La forme pointée CHE-106.063.525 est la présentation utilisée par uid.admin.ch et n'est pas saisie ici.  |
| legal_form | 0..1 <br/> [LegalFormEnum](LegalFormEnum.md) | Forme juridique de l'organisation. Voir le vocabulaire contrôlé : https://register.ld.admin.ch/i14y/concept/legalForm  |
| landing_page | * <br/> [MultilingualUri](MultilingualUri.md) | Site web fournissant de plus amples informations. Lorsque le site est publié à une adresse propre par langue, une entrée est saisie par langue.  |
| parent_groups | * <br/> [GroupReference](GroupReference.md) | Référence aux groupes supérieurs sous forme de GroupReference, c'est-à-dire indiquée au moyen de leur local_id ou de leur global_uri. Seule une véritable relation de subordination y a sa place : le parti faîtier d'un parti cantonal, la hiérarchie au sein de l'exécutif, une sous-commission rattachée à sa commission ou un groupe parlementaire rattaché à son parlement. (parentGroup est généralement utilisé au sein d'un même group_type, mais les liens intertypes sont autorisés, p. ex. groupe parlementaire → parlement.) Les partis qui portent un groupe parlementaire ne lui sont pas supérieurs et ne sont donc pas indiqués ici.  |
| spatial | 0..1 <br/> [String](String.md) | Référence spatiale à une ressource LINDAS (numéro OFS de commune, numéro OFS de canton, district ou pays). Formats : commune : https://ld.admin.ch/municipality/1234, district : https://ld.admin.ch/district/2301, canton : https://ld.admin.ch/canton/23, pays : https://ld.admin.ch/country/CHE.  |
| contacts | * <br/> [Contact](Contact.md) | Informations de contact (e-mail, site web, réseaux sociaux). Directive : l'e-mail est quasi obligatoire et devrait toujours être fourni lorsqu'il est disponible.  |
| addresses | * <br/> [Address](Address.md) | Adresses avec type (privée, professionnelle, locale).  |
| statutes_url | 0..1 <br/> [String](String.md) | URL vers les statuts du parti (PDF ou page web ; facultatif pour les partis).  |
| party_color | 0..1 <br/> [String](String.md) | Couleur du parti sous forme de valeur hexadécimale (facultatif pour les partis, p. ex. « #FF0000 »).  |
| date_created | 0..1 <br/> [Date](Date.md) | La date à laquelle une entité a été créée. <br/><br/>Héritage : [HasCreationModificationDates](HasCreationModificationDates.md) |
| datetime_created | 0..1 <br/> [Datetime](Datetime.md) | La date et l'heure auxquelles une entité a été créée. <br/><br/>Héritage : [HasCreationModificationDates](HasCreationModificationDates.md) |
| date_modified | 0..1 <br/> [Date](Date.md) | La date à laquelle une entité a été modifiée pour la dernière fois. <br/><br/>Héritage : [HasCreationModificationDates](HasCreationModificationDates.md) |
| datetime_modified | 0..1 <br/> [Datetime](Datetime.md) | La date et l'heure auxquelles une entité a été modifiée pour la dernière fois. <br/><br/>Héritage : [HasCreationModificationDates](HasCreationModificationDates.md) |
| valid_from | 0..1 <br/> [Date](Date.md) | La date à partir de laquelle l'information est valable. <br/><br/>Héritage : [HasTemporalValidity](HasTemporalValidity.md) |
| valid_through | 0..1 <br/> [Date](Date.md) | La date jusqu'à laquelle l'information est valable, incluse. <br/><br/>Héritage : [HasTemporalValidity](HasTemporalValidity.md) |
| is_active | 0..1 <br/> [Boolean](Boolean.md) | Indique si l'information est actuellement valable. Peut être utile lorsque cette information est explicitement disponible. <br/><br/>Héritage : [HasTemporalValidity](HasTemporalValidity.md) |





### Utilisations

| Utilisé par | Dans le slot | Rôle | Élément |
| ---  | --- | --- | --- |
| [Container](Container.md) | [groups](groups.md) | range | [Group](Group.md) |














### Exemples
#### Exemple Group : Cantonal party referencing its national party

```yaml
groups:
- global_uri: https://www.evp-bs.ch/
  label:
  - value: Evangelische Volkspartei Basel-Stadt
    language: de
  abbreviation:
  - value: EVP BS
    language: de
  group_type:
    group_type_enum: party
    label:
    - value: Partei
      language: de
  spatial: https://ld.admin.ch/canton/12
  parent_groups:
  - global_uri: https://www.evppev.ch/
    label: Evangelische Volkspartei der Schweiz
    abbreviation:
    - value: EVP
      language: de

```
#### Exemple Group : Council bureau referencing its parliament

```yaml
groups:
- local_id: '50'
  global_uri: https://grosserrat.bs.ch/gremien/praesidium-und-buero
  label:
  - value: Büro des Grossen Rates
    language: de
  group_type:
    group_type_enum: council_bureau
    label:
    - value: Ratsbüro
      language: de
  spatial: https://ld.admin.ch/canton/12
  parent_groups:
  - local_id: '33'
    global_uri: https://www.grosserrat.bs.ch/
    label: Grosser Rat Basel-Stadt

- local_id: '33'
  global_uri: https://www.grosserrat.bs.ch/
  label:
  - value: Grosser Rat Basel-Stadt
    language: de
  group_type:
    group_type_enum: council_legislative
    label:
    - value: Parlament (Legislativrat)
      language: de
  spatial: https://ld.admin.ch/canton/12

```
#### Exemple Group : Association with UID and legal form from the commercial register

```yaml
groups:
- global_uri: https://www.frc.ch/
  organization_uid: CHE106063525
  legal_form: '0109'
  label:
  - value: Fédération romande des consommateurs
    language: fr
  abbreviation:
  - value: FRC
    language: fr
  group_type:
    group_type_enum: association
    label:
    - value: Verein
      language: de
  spatial: https://ld.admin.ch/canton/22

```
#### Exemple Group : State chancellery referencing its government

```yaml
groups:
- local_id: '7172'
  global_uri: https://www.bs.ch/regierungsrat/staatskanzlei
  label:
  - value: Staatskanzlei Basel-Stadt
    language: de
  group_type:
    group_type_enum: council_secretariat
    label:
    - value: Staatskanzlei
      language: de
  spatial: https://ld.admin.ch/canton/12
  parent_groups:
  - local_id: '1300'
    global_uri: https://www.regierungsrat.bs.ch/
    label: Regierungsrat Basel-Stadt

- local_id: '1300'
  global_uri: https://www.regierungsrat.bs.ch/
  label:
  - value: Regierungsrat Basel-Stadt
    language: de
  group_type:
    group_type_enum: council_executive
    label:
    - value: Regierung (Exekutivrat)
      language: de
  spatial: https://ld.admin.ch/canton/12

```
#### Exemple Group : Interest group with a trilingual name and contact

```yaml
groups:
- local_id: '6627'
  global_uri: https://www.parlament.ch/de/organe/gruppen/konsumenteninformation-und-schutz
  label:
  - value: Konsumenteninformation und -schutz
    language: de
  - value: Information et défense des consommateurs
    language: fr
  - value: Informazione e tutela dei consumatori
    language: it
  description:
  - value: >-
      L'intergroupe parlementaire « Information et défense des consommateurs » réunit
      toutes les sensibilités politiques. Cet intergroupe a pour mission d'informer
      et de sensibiliser les élu·e·s aux questions relatives à la défense des consommateur·rice·s
      en Suisse.
    language: fr
  landing_page:
  - value: https://www.parlament.ch/centers/documents/de/gruppen-der-bundesversammlung.pdf
    language: de
  contacts:
  - contact_type: email
    value: l.altwegg@frc.ch
    label: Sekretariat
  - contact_type: phone
    value: +41 21 331 00 95
    label: Sekretariat
  addresses:
  - address_type: businessAddress
    address_uri: https://geo.ld.admin.ch/location/address/101009806
    street_address: Fédération romande des consommateurs, Rue de Genève 17, case postale
      585
    postal_code: 1001
    postal_locality: Lausanne
    country: CH
  group_type:
    group_type_enum: interest_group
    label:
    - value: Interessengruppe
      language: de
    - value: Groupe d'intérêt
      language: fr
    - value: Gruppo d'interesse
      language: it
  spatial: https://ld.admin.ch/country/CHE
  valid_from: '2012-01-01'

```
#### Exemple Group : Parliamentary group referencing the parliament it belongs to

```yaml
groups:
- local_id: '1266'
  global_uri: https://grosserrat.bs.ch/gremien/parteien-und-fraktionen/mitte-evp
  label:
  - value: Die Mitte / Evangelische Volkspartei
    language: de
  group_type:
    group_type_enum: parliamentary_group
    label:
    - value: Fraktion
      language: de
  spatial: https://ld.admin.ch/canton/12
  parent_groups:
  - local_id: '33'
    global_uri: https://www.grosserrat.bs.ch/
    label: Grosser Rat Basel-Stadt

```
#### Exemple Group : Bilingual delegation to an intercantonal body

```yaml
groups:
- local_id: '5000'
  global_uri: https://www.fr.ch/parlinfo/app/organizations/a1acb0c030d54b3baed840fe8bbed6b5
  label:
  - value: Freiburger Delegation IPK strafrechtliche Einschliessung
    language: de
  - value: Délégation FR à la CIP détention pénale
    language: fr
  abbreviation:
  - value: Del-StRFE
    language: de
  - value: Del-DetPen
    language: fr
  description:
  - value: >-
      Die Interparlamentarische Aufsichtskommission strafrechtliche Einschliessung
      besteht aus 18 Grossrätinnen und Grossräten aus den sechs Vertragskantonen Freiburg,
      Genf, Jura, Neuenburg, Waadt und Wallis.
    language: de
  - value: >-
      La Commission interparlementaire de contrôle détention pénale est composée de
      18 députés issus des six cantons partenaires : Fribourg, Genève, Jura, Neuchâtel,
      Vaud et Valais.
    language: fr
  landing_page:
  - value: https://www.fr.ch/de/parlinfo/app/organizations/a1acb0c030d54b3baed840fe8bbed6b5
    language: de
  - value: https://www.fr.ch/parlinfo/app/organizations/a1acb0c030d54b3baed840fe8bbed6b5
    language: fr
  group_type:
    group_type_enum: delegation
    label:
    - value: Delegation
      language: de
    - value: Délégation
      language: fr
  spatial: https://ld.admin.ch/canton/10
  valid_from: '2007-12-12'

```
#### Exemple Group : Committee referencing its cantonal council

```yaml
groups:
- local_id: '3'
  global_uri: >-
    https://ar.ch/kantonsrat/kommissionen/staendige-kommissionen-des-kantonsrates/geschaeftspruefungskommission/
  label:
  - value: Geschäftsprüfungskommission
    language: de
  abbreviation:
  - value: GPK
    language: de
  group_type:
    group_type_enum: committee
    label:
    - value: Kommission
      language: de
  spatial: https://ld.admin.ch/canton/15
  parent_groups:
  - local_id: '34'
    global_uri: https://www.ar.ch/kantonsrat/
    label: Kantonsrat Appenzell Ausserrhoden

- local_id: '34'
  global_uri: https://www.ar.ch/kantonsrat/
  label:
  - value: Kantonsrat Appenzell Ausserrhoden
    language: de
  group_type:
    group_type_enum: council_legislative
    label:
    - value: Parlament (Legislativrat)
      language: de
  spatial: https://ld.admin.ch/canton/15

```
#### Exemple Group : Extra-parliamentary commission with decision-making powers

```yaml
groups:
- global_uri: https://www.weko.admin.ch/
  label:
  - value: Wettbewerbskommission
    language: de
  - value: Commission de la concurrence
    language: fr
  - value: Commissione della concorrenza
    language: it
  abbreviation:
  - value: WEKO
    language: de
  - value: COMCO
    language: fr
  - value: COMCO
    language: it
  landing_page:
  - value: https://www.weko.admin.ch/de
    language: de
  - value: https://www.weko.admin.ch/fr
    language: fr
  - value: https://www.weko.admin.ch/it
    language: it
  group_type:
    group_type_enum: committee_extraparliamentary
    label:
    - value: Ausserparlamentarische Kommission
      language: de
  spatial: https://ld.admin.ch/country/CHE

```
#### Exemple Group : Municipal parliament with spatial reference

```yaml
groups:
- local_id: '700'
  global_uri: >-
    https://www.stadt.sg.ch/home/verwaltung-politik/demokratie-politik/stadtparlament.html
  label:
  - value: Stadtparlament St. Gallen
    language: de
  group_type:
    group_type_enum: council_legislative
    label:
    - value: Parlament (Legislativrat)
      language: de
  spatial: https://ld.admin.ch/municipality/3203

```






</div>