# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

eCH Specialist Group Political Affairs: LinkML schemas from which documentation, JSON/RDF outputs and DOCX/PDF files are generated. One folder per eCH standard:
- `ech-0292_meta/`: Metaprozesse zu politischen Geschäften; `input/schema_common.yaml` holds the elements shared by all standards
- `ech-0293_operations/`: Öffentlicher Ratsbetrieb (parliamentary operations)
- `ech-0294_actors/`: Politische Akteure (political actors)
- `ech-0295_affairs/`: Parlamentarische Geschäfte (parliamentary affairs)
- `ech-0296_laws/`: Erlasse und Gesetzestexte (laws and legal texts)
- `ech-0297_consultations/`: Öffentliche Konsultationen (public consultations)
- `tutorial/`: LinkML demonstration and learning materials

Each folder has `input/` (hand-written: `schema.yaml`, `data_*.yaml`, numbered `NN_*.md` chapters, per language in `input/{de,fr,en}/` where multilingual, `template.docx`), `misc/` (notes, references) and `output/` (generated — do not edit by hand).

## Pipeline and Commands

> **Canonical guide:** `docs/common/workflow.md` describes the whole build — examples extraction, `gen-doc`, `{{include:…}}` merging, per-language DOCX/PDF, releases. Read it before touching the doc build and keep it in sync when the pipeline changes. CI helper scripts live in `.github/workflows/scripts/`; the workflow files `.github/workflows/ech-*.yaml` are the authoritative command reference.

- Install: `pip install -r requirements.txt` (a venv exists in `.venv/`)
- Validate example data: `linkml-validate -s <ech-folder>/input/schema.yaml -C Container <ech-folder>/input/data_x.yaml`
- RDF / JSON conversion: run **from inside `<ech-folder>/input/`**, as CI does — `linkml-convert -s schema.yaml -t rdf data_x.yaml`. From the repo root the relative import of `schema_common` does not resolve. Restricting the target class with `-C` makes imported prefixes (e.g. `mcm:`) come out unresolved; leave it off when checking RDF.
- `linkml-validate` does not catch undeclared CURIE prefixes in data; only the RDF conversion does ("Unknown CURIE prefix"). Run it after adding new prefixes to example data.
- CI workflows exist for ech-0292 (de only), ech-0293, ech-0294, ech-0296 and tutorial. **ech-0295 has none** — nothing checks it automatically, so validate and convert by hand. **ech-0297** has a workflow only for the AKN4CH-consultation profile (`input/schema_kav*.yaml`, `data_kav_*.yaml` → `output/schema_kav*.xsd`, `data_kav_*.xml`, checked against `schema_kav.xsd` and the official `akomantoso30.xsd`); its main `schema.yaml` is still unchecked.

## LinkML Best Practices

- **Multilingualism (keep ALL languages in sync)**: Every class, slot, enum and permissible value carries its description in English (`description:`), German (`annotations.description_de:`) and French (`annotations.description_fr:`). Whenever one changes, update the other two in the same change — a missing translation falls back to English in the translated document. Exception: ech-0295 still uses the older `[en] … [de] …` form inside `description`; follow the file's convention unless migrating it deliberately.
- **MultilingualString**: Required for all language-specific strings with text/language slots.
- **Identifiers**: Use CURIE format (e.g., `ops:1234` not `1234`); every prefix used in data must be declared in that standard's `prefixes`.
- **DateTime**: ISO format with timezone (UTC or offset).
- **Slots vs Attributes**: `slot` for properties reused across classes, `attribute` for class-exclusive ones. Only reuse slots with general descriptions; otherwise create specific slots. Prefer one shared slot narrowed via `slot_usage` (e.g. `multivalued: true`) over a second slot for the same relation — two slots mean two RDF predicates.
- **References across standards**: Content lives only in the standard that defines it. Another standard points at it through the minimal `…Reference` classes in `schema_common` (`PersonReference`, `GroupReference`, `MeetingReference`, `AgendaItemReference`, `VotingReference`, `SpeechReference`: `HasReferenceIdentification` + `any_of` local_id/global_uri), never by inlining a copy or a bare `uriorcurie`. Event references require `datetime_actual` (date and time).
- **Wikidata identifiers**: Use the entity IRI `http://www.wikidata.org/entity/Q…` (`http`, `wd:` namespace), not the page URL `https://www.wikidata.org/wiki/Q…`.
- **Element names**: `gen-doc` writes one file per element named after it, so names differing only by case (`Protocol` / `protocol`, slot `date` / type `Date`) collide on macOS. Prefix the slot instead (e.g. `has_protocol`, `event_…`).

## Writing Style (authored German prose)

- **Terminology**: Name the introduction chapter „Einleitung", not „Einführung".
- **Gender-inclusive language**: In German text (`input/NN_*.md` and `[de]` descriptions) use paired forms (Paarform), e.g. „Politikerinnen und Politiker", not the generic masculine.
- **Purpose of the authored prose (all standards)**: The text around the `{{include:…}}` schema docs must not be goal/marketing prose and must not restate what `gen-doc` already renders. It reads like an *erläuternder Bericht* to a law revision: the **Eigenheiten and deliberate modelling decisions that do not follow from the schema** — the why, special cases, conventions, delimitations. No generic sections like „Einführung und Zielsetzung", „Kernziele", „Anwendungszwecke".

## Researching other eCH standards

When citing another eCH standard, **always establish the current version first**:
- Do not trust search results or PDF footers for the version — they often show superseded versions and the status at publication time.
- Start at the landing page without version (e.g. `https://www.ech.ch/de/ech/ech-0097/`) and follow it to „Aktuellste Version". A versioned URL that is not current shows the banner „Sie befinden sich nicht auf der genehmigten Version".
- Read the version page's own fields: `Status` („Genehmigt" / „Aufgehoben" / „Abgelöst"), `Reifegrad`, `Beschluss am` (may be later than publication — the withdrawal date), `Lebenszyklus`.
- Watch for content that moved: e.g. eCH-0097 (UID) is `Aufgehoben` since 20. März 2024; per eCH-0098 V6.1.0 the UID is now defined in eCH-0108. Cite the standard carrying the definition today.
- Verify a version exists before writing it down (`https://www.ech.ch/de/ech/ech-<nnnn>/<version>`) and state versions only where checked.
