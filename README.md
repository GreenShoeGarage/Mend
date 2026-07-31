# MEND v1.4

**Repair evidence instrument**  
**ORDS 0.3**

MEND is a local-first web application for recording, exploring, validating, and exporting structured evidence about attempts to repair physical objects.

The core workflow remains:

**Capture → Diagnose → Attempt → Record Outcome → Analyze → Share**

The Easy Mode capture path is intentionally compact. The v1.1–v1.4 work adds standards architecture, analytics, category mapping, validation, and import tooling behind that workflow rather than making field entry more complicated.

## Run MEND

Open `MEND-v1.4.html` in a modern browser.

No account or server is required for normal use. Projects and records are stored in browser storage. Browser storage is persistence, **not backup**, so export important datasets regularly.

## v1.4 feature set

### v1.1 — ORDS schema hardening

- Central ORDS 0.3 schema registry
- Official 40-category codelist
- Official repair status and barrier codelists
- Explicit required vs optional fields
- Explicit ORDS record layer mirrored under `record.ords`
- Separate `record.mend` extension layer
- Separate `record.provenance` layer
- Migration of v1.0 records into the hardened record structure
- Derived age/year provenance
- MEND and ORDS versioning kept independent

### v1.2 — analytics engine

- Shared filter context
- Attempts, Fixed Rate, Recovery Potential, End-of-life rate, Unknown count
- Median age, brand count, event count
- ORDS category outcome analysis
- Partner category analysis
- Brand evidence with sample sizes
- Problem-tag analysis while preserving original ORDS problem text
- Barrier analysis
- Product-age bands
- Country analysis
- Time-series analysis
- Descriptive insight cards
- Drilldown from aggregates to source repair records

MEND does not collapse repair evidence into a universal repairability score.

### v1.3 — category mapper

Advanced Mode now includes **MAPPINGS**.

- Partner category → ORDS category workspace
- Suggested mappings
- Explicit approval before a suggestion becomes a mapping
- Approved / Suggested / Unresolved states
- Mapping history
- Bulk application of approved mappings
- Original `partner_product_category` is never overwritten
- ORDS `product_category` and `product_category_id` remain separate fields

### v1.4 — Standard Check, data quality, and import workspace

Advanced Mode now separates:

- **DATA VALID** — required fields and field rules pass
- **EXPORT READY** — data can be emitted as standards-oriented ORDS CSV
- **PUBLICATION READY** — export-ready plus explicitly configured CC BY-SA 4.0 metadata and a public download URL

Publication readiness is configuration validation only. MEND does not claim that a remote URL is actually reachable.

Data-quality dimensions include:

- required-field completeness
- category mapping completeness
- Unknown outcomes
- missing brands
- missing ages
- missing End-of-life barriers
- duplicate IDs
- questionable dates
- invalid ISO alpha-3 country codes
- potentially identifying text

No opaque aggregate quality score is generated.

## Import workspace

Supported inputs:

- ORDS CSV
- generic CSV
- JSON record arrays
- XLSX / XLS
- full MEND project JSON

Generic import provides:

- source-column → ORDS-field mapping
- common alias suggestions
- mapping presets
- preview before commit
- duplicate detection
- validation errors and warnings
- import history
- source-row provenance
- explicit transformation logs

MEND never silently replaces an imported ID.

### XLSX notes

MEND first attempts to parse XLSX locally using browser ZIP decompression and XML parsing. If the browser cannot locally decode the workbook, MEND can lazily load SheetJS as a fallback. CSV and JSON import do not require network access.

Legacy binary `.xls` files may require the SheetJS fallback. For guaranteed fully offline transfer, CSV is recommended.

## ORDS guardrails

MEND treats ORDS as the standards-controlled layer and adds functionality around it.

- MEND problem tags do not replace the ORDS `problem` field.
- MEND extensions do not become ORDS fields.
- `repair_status` uses only ORDS 0.3 codes 0–3.
- `repair_barrier_if_end_of_life` is rejected for non-End-of-life records.
- ORDS product categories use the official category codelist and IDs.
- Optional ORDS fields are not falsely treated as required compliance fields.
- Original partner categories are preserved.
- Source values and import transformations are retained.
- ORDS CSV uses official ORDS field names, one repair attempt per row.

## Projects and sample data

- New projects start empty.
- Sample data is always opt-in.
- Loading demo data into a populated real project creates a separate demo project rather than mixing evidence.
- Multiple local projects are supported.

## Editing safety

Editing a record is now atomic: the original record remains in the project until the edited record successfully validates and is saved.

## Files

- `MEND-v1.4.html` — application
- `README.md` — this file
- `CHANGELOG.md` — release changes
- `ROADMAP.md` — remaining development roadmap
- `SPECIFICATION.md` — original build specification

## Next milestone

**v1.5 — Repair Evidence**

The next release adds the richer evidence narrative while keeping ORDS fields intact:

OBJECT → PROBLEM → OBSERVATIONS → DIAGNOSIS → ACTION → OUTCOME → BARRIER → EVIDENCE

with explicit **OBSERVED** vs **INFERRED** notes and attachment metadata.
