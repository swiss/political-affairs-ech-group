\newpage

# Mitgliedschaften (Memberships)

Das Membership-Schema bildet die Beziehung zwischen Personen und Gruppen ab und ist das zentrale Bindeglied im Akteur-Schema.

- **Abgrenzung zu Interessenbindungen (`InterestLink`):** `Membership` erfasst die *formale Zugehörigkeit* einer Person zu einer Gruppe, wie sie das publizierende Organ selbst führt (z. B. Partei-, Kommissions- oder Parlamentsmitgliedschaft). Die privaten, äusseren Verbindungen zu Organisationen *ausserhalb* des publizierenden Organs – Interessenbindungen und Interessenkonflikte – sind bewusst davon getrennt und werden über `InterestLink` abgebildet (siehe folgendes Kapitel).
- **Referenz mit Momentaufnahme statt Einbettung (`person_reference`/`group_reference`):** Eine Mitgliedschaft verweist auf Person und Gruppe und hält dabei deren wichtigste Identifikationsmerkmale zum Zeitpunkt der Verknüpfung fest. So bleibt der Eintrag historisch korrekt, auch wenn sich Person oder Gruppe später ändern.
- **Aktivität explizit oder abgeleitet (`is_active`):** Ob eine Mitgliedschaft aktiv ist, kann explizit über `is_active` gesetzt oder aus der zeitlichen Gültigkeit abgeleitet werden. Ist `is_active` nicht gesetzt, ergibt sich die Aktivität aus `valid_from`/`valid_through`.
- **Mitgliedschaft ≠ Stimmrecht (`authorized_to_vote`):** Das Stimmrecht wird getrennt von der Mitgliedschaft geführt – typischerweise `false` bei Ersatzmitgliedern (ausser im Einsatz), Beobachtenden, dem Sekretariat und Gästen.
- **Rolle als kontrolliertes Vokabular mit Freitext-Option (`role_type`):** Die Rolle in der Gruppe (z. B. Mitglied, Präsidium, Stellvertretung) wird über ein kontrolliertes Vokabular (`RoleEnum`) angegeben; für nicht abgedeckte Rollen dient der Wert `other` mit einer freien Bezeichnung.
- **Wahlkreis an der Mitgliedschaft statt an der Person (`electoral_district`):** Der Wahlkreis beschreibt nicht die Person, sondern das Mandat – dieselbe Person kann über die Zeit oder auf verschiedenen föderalen Ebenen aus unterschiedlichen Wahlkreisen gewählt sein. `ElectoralDistrict` führt deshalb keine eigene zeitliche Gültigkeit, sondern erbt die `valid_from`/`valid_through` der umschliessenden Mitgliedschaft. Für die Identifikation sind die LINDAS-Ressourcen der Schweizer Raumeinheiten vorgesehen (siehe `global_uri`). Ob ein Wahlkreis so identifizierbar ist, hängt davon ab, ob er mit einer amtlichen Raumeinheit zusammenfällt: Im Kanton Basel-Stadt sind die Wahlkreise Riehen und Bettingen Gemeinden und haben eine LINDAS-Ressource, während Grossbasel-Ost, Grossbasel-West und Kleinbasel Wohnviertel der Gemeinde Basel zusammenfassen und keine haben. Wahlkreise ohne amtliche Entsprechung erhalten einen Identifikator im Namensraum der publizierenden Stelle.

{{include:ech-0294_actors/output/docs/Membership.md}}

{{include:ech-0294_actors/output/docs/RoleType.md}}

{{include:ech-0294_actors/output/docs/RoleEnum.md}}

{{include:ech-0294_actors/output/docs/ElectoralDistrict.md}}