# FIELD INSTRUMENT: MEND

Build **MEND**, a local-first Field Instrument for recording, exploring, and reporting structured evidence about attempts to repair physical objects.

MEND should be built around the **Open Repair Data Standard (ORDS) Version 0.3** and should capture the standard's fields faithfully while adding an optional Field Instrument layer for richer repair documentation and analytics.

Reference standard:

https://standard.openrepair.org/standard.html#input-fields

The core philosophy is:

**Record the repair. Learn from the repairs.**

MEND is not primarily an inventory system, work-order system, maintenance scheduler, or repair tutorial. It is an evidence instrument for understanding what breaks, what gets fixed, what prevents repair, how long products survive, and how those patterns change across products, brands, places, groups, and time.

## CORE WORKFLOW

**Capture → Diagnose → Attempt → Record Outcome → Analyze → Share**

The normal workflow should require as little typing as possible during an actual repair session.

A repair record represents **one repair attempt on one object**.

---

# 1. EASY MODE

Easy Mode should be the default.

The entire repair-entry workflow should fit comfortably on one screen or in a short guided sequence.

### Step 1 — Object

Capture:

* Partner product category
* ORDS product category
* Brand
* Approximate age or year of manufacture

Allow:

* Unknown values
* approximate age
* quick category search
* recently used categories
* favorite categories

If year of manufacture is known, calculate approximate product age.

If age is known, optionally estimate year of manufacture.

Clearly label derived values.

### Step 2 — Problem

Ask:

**What is wrong with it?**

Capture the ORDS `problem` field as free text.

Provide optional structured tags underneath the free text such as:

* Does not power on
* Intermittent
* Mechanical damage
* Electrical fault
* Battery
* Power supply
* Connector
* Cable
* Switch/control
* Motor
* Heating
* Display
* Audio
* Software/firmware
* Contamination
* Wear
* Broken enclosure
* Unknown

These tags are MEND extensions.

Do not replace or alter the original ORDS problem field.

### Step 3 — Outcome

Make the four ORDS repair statuses visually prominent:

**FIXED**

The object can continue to be used.

**REPAIRABLE**

The repair was not completed, but reasonable next steps are known.

**END OF LIFE**

Repair is not considered realistic or cost-effective.

**UNKNOWN**

Outcome is not known.

Store the official ORDS value rather than inventing another status system.

### Step 4 — Barrier

If and only if the outcome is **End of life**, reveal the ORDS repair barrier control.

Options:

1. Spare parts not available
2. Spare parts too expensive
3. No way to open product
4. Repair information not available
5. Lack of equipment
6. Item too worn out

Do not display this field as a normal required question for Fixed or Repairable records.

### Step 5 — Save

Automatically populate or request:

* unique record ID
* event date
* country
* data provider
* group identifier if configured
* record date

Provide a large:

**SAVE REPAIR**

button.

After saving, immediately allow:

**NEW REPAIR**

so the instrument works efficiently at repair events.

---

# 2. OPEN REPAIR DATA STANDARD

Implement ORDS fields explicitly.

## Product-related

### `partner_product_category`

Required.

The category used by the organization collecting the repair data.

Allow organizations to define their own controlled category list.

### `product_category`

ORDS product category.

Use the official ORDS category codelist.

Store both the human-readable category and corresponding category ID where applicable.

### `product_category_id`

Store the ORDS identifier associated with the selected product category.

### `brand`

Free text.

Include autocomplete based on brands previously entered, but never force normalization that changes the original value without the user approving it.

### `year_of_manufacture`

YYYY.

May be approximate.

### `product_age`

Number of years, allowing one decimal place.

Support deriving product age from:

event date − year of manufacture

or estimating year of manufacture from:

event date − product age.

Mark calculated values as derived internally.

---

# 3. REPAIR-RELATED DATA

### `problem`

Required free-text description.

Prevent accidental personal information from being entered where practical.

Provide a visible reminder:

**Describe the object and fault, not the owner.**

### `repair_status`

Required.

ORDS values:

* 0 — Unknown
* 1 — Fixed
* 2 — Repairable
* 3 — End of life

### `repair_barrier_if_end_of_life`

Optional and only applicable when status is End of life.

ORDS values:

* 1 — Spare parts not available
* 2 — Spare parts too expensive
* 3 — No way to open product
* 4 — Repair information not available
* 5 — Lack of equipment
* 6 — Item too worn out

Validate this relationship during entry and import.

---

# 4. SESSION-RELATED DATA

### `id`

Required.

Generate a unique local ID automatically unless an imported record already contains one.

Never silently replace imported IDs.

Detect duplicate IDs.

### `event_date`

Required.

YYYY-MM-DD.

Default to today's date.

Allow a repair event to establish a default date for many subsequent records.

### `country`

Required.

Store a three-letter ISO country code.

Allow an organization's default country to be configured so volunteers do not repeatedly enter it.

### `group_identifier`

Optional.

Allow a repair cafe, makerspace, community group, shop, institution, or other repair group to define a persistent identifier.

---

# 5. PROVIDER-RELATED DATA

### `data_provider`

Required.

Set this in organization settings and automatically apply it to records.

Allow override when importing data from multiple providers.

### `record_date`

YYYY-MM-DD.

Automatically update when a repair record changes.

Keep the original event date separate.

---

# 6. REPAIR SESSION MODE

Add a dedicated **SESSION MODE** optimized for repair cafes, makerspaces, workshops, classrooms, community events, and repair clinics.

Create a session with:

* session name
* event date
* country
* provider
* group identifier
* optional location
* optional notes

Once active, these values become defaults for every new repair.

Display:

**SESSION ACTIVE**

along with:

* number of objects seen
* fixed
* repairable
* end of life
* unknown
* repair success rate

Provide a large:

**+ REPAIR**

control.

The interface should support rapid repeated data entry.

---

# 7. ANALYTICS DASHBOARD

The dashboard is a primary feature of MEND.

Do not reduce repairability to one universal score.

Show multiple dimensions separately.

## Overview

Display:

* Total repair attempts
* Fixed
* Repairable
* End of life
* Unknown
* Fixed rate
* Repairable-or-fixed rate
* End-of-life rate
* Median product age
* Number of brands
* Number of product categories
* Number of repair events
* Number of groups

Define metrics clearly.

### Fixed Rate

Fixed / known outcomes

where known outcomes exclude Unknown.

### Recovery Potential

Fixed + Repairable / known outcomes

Label this clearly rather than calling it a repair success rate.

Allow Unknown records to remain visible.

Never silently remove Unknown data from charts.

---

# 8. PRODUCT ANALYTICS

Analyze repair outcomes by:

* ORDS product category
* partner product category
* brand
* product age
* manufacture year

Show:

### Repair Outcome by Category

For each category:

* attempts
* fixed %
* repairable %
* end-of-life %
* unknown %

### Product Age

Visualize:

* age distribution
* age at repair
* median age by category
* median age by brand
* outcome versus age

Avoid implying that product age alone caused a repair outcome.

---

# 9. FAILURE ANALYTICS

The ORDS problem field is free text.

Preserve the original text exactly.

Add a separate optional analysis layer that can classify or tag recurring problems.

Show:

**COMMON PROBLEMS**

with:

* problem tags
* frequency
* affected categories
* affected brands
* repair outcomes

Allow users to open the underlying records supporting every aggregate.

Never make an analysis result a dead-end chart.

---

# 10. REPAIR BARRIER ANALYTICS

Create a major visualization called:

# BARRIERS TO REPAIR

Analyze End-of-life records by:

* spare parts unavailable
* spare parts too expensive
* impossible to open
* repair information unavailable
* equipment unavailable
* item too worn out

Show:

* count
* percentage of End-of-life records
* percentage of all attempts
* category
* brand
* year
* group
* country

Example insight:

**42% of end-of-life coffee-maker repairs were associated with unavailable spare parts.**

Clearly describe this as an association within the dataset, not proof of causation.

---

# 11. BRAND ANALYTICS

Create a **BRANDS** view.

For every brand with sufficient records show:

* attempts
* fixed
* repairable
* end of life
* median age
* common problems
* common barriers
* product-category distribution

Do not generate simplistic:

"Best Brand"

or

"Worst Brand"

rankings.

Sample sizes must always be shown.

Brands with very small samples should display:

**LIMITED DATA**

---

# 12. TIME ANALYTICS

Analyze:

* repairs per month
* repairs per year
* fixed rate over time
* category prevalence over time
* barrier prevalence over time
* age at repair over time

Allow:

* date range selection
* calendar year
* event comparison

---

# 13. GROUP AND EVENT ANALYTICS

Allow analysis by:

* provider
* group
* repair event
* country

Show operational metrics such as:

* repairs handled
* outcome distribution
* categories encountered
* common problems
* common barriers

Do not use these numbers to create competitive volunteer rankings.

---

# 14. DATA EXPLORER

Create a spreadsheet-like **RECORDS** view.

Columns should correspond directly to ORDS fields plus optional MEND extension fields.

Features:

* search
* sort
* filter
* column visibility
* multi-filter
* date range
* category filter
* brand filter
* status filter
* barrier filter
* provider filter
* group filter
* country filter

Clicking a record opens its full repair evidence.

Bulk edit only where safe.

Never silently rewrite imported source values.

---

# 15. FIELD INSTRUMENT EXTENSIONS

ORDS compatibility is the core data layer.

MEND may collect richer optional evidence in a separate namespace or extension structure.

Potential extension fields:

## Object

* model
* model number
* serial number
* object description
* owner-estimated purchase year
* acquisition type
* estimated replacement cost

Serial numbers should be disabled by default because they may unnecessarily identify individual objects.

## Repair

* diagnosis
* suspected cause
* confirmed cause
* repair action
* parts used
* tools used
* repair duration
* repairer notes
* follow-up required
* safety issue
* previous repair evidence

## Parts

For each part:

* description
* manufacturer
* part number
* quantity
* cost
* original / aftermarket / fabricated / salvaged / generic
* available locally
* lead time

## Evidence

Allow attachments:

* photographs
* diagrams
* receipts
* manuals
* measurements
* screenshots

Keep attachments separate from standards-compliant exports unless explicitly requested.

---

# 16. REPAIR TIMELINE

Each record should have a simple evidence timeline:

**Received → Diagnosed → Attempted → Outcome**

Optional richer entries can include:

* opened
* cleaned
* measured
* part identified
* part replaced
* adjusted
* soldered
* fabricated
* reassembled
* tested
* deferred

The timeline should support field documentation without turning MEND into a heavyweight work-order platform.

---

# 17. EVIDENCE VIEW

A repair record should visually tell the story of the repair.

Use sections:

## OBJECT

What was brought in?

## PROBLEM

What was wrong?

## OBSERVATIONS

What was observed?

## DIAGNOSIS

What appears to have failed?

## ACTION

What was attempted?

## OUTCOME

Fixed, Repairable, End of life, or Unknown.

## BARRIER

If relevant, what prevented repair?

## EVIDENCE

Photos, notes, parts, measurements, and references.

Clearly separate:

**OBSERVED**

from

**INFERRED**

where extended diagnostic notes are used.

---

# 18. ORDS COMPLIANCE CHECKER

Create a dedicated:

**STANDARD CHECK**

tool.

Before export, inspect the dataset for:

* missing required values
* invalid repair statuses
* invalid barrier codes
* barriers attached to inappropriate statuses
* invalid dates
* invalid country codes
* invalid product categories
* duplicate IDs
* malformed product ages
* unmapped partner categories
* accidental personal information indicators

Results:

**READY**

**WARNINGS**

**ERRORS**

Clicking any issue should show the affected records.

Never silently fix source data.

Offer explicit repair actions.

---

# 19. IMPORT

Support:

* ORDS CSV
* CSV
* JSON
* XLSX
* MEND project JSON

During generic CSV/XLSX import, provide a mapping workspace:

SOURCE COLUMN → MEND / ORDS FIELD

Example:

`item_type` → `partner_product_category`

`maker` → `brand`

`result` → `repair_status`

Allow mappings to be saved as presets.

---

# 20. CATEGORY MAPPING

Because partner categories and ORDS categories are intentionally separate, provide:

# CATEGORY MAPPER

Show:

**PARTNER CATEGORY**

→

**ORDS CATEGORY**

Mappings can be:

* automatic suggestion
* manually approved
* unresolved

Never overwrite the original partner category.

Maintain the mapping as separate metadata.

Show unmapped records prominently.

---

# 21. EXPORT

Support:

### ORDS CSV

One repair attempt per row.

Use official ORDS field names.

### ORDS JSON

Structured representation of the same records.

### Full MEND JSON

Contains:

* ORDS data
* MEND extensions
* settings
* category mappings
* sessions
* evidence metadata

### CSV

User-selected columns.

### XLSX

Include sheets:

* Repairs
* Events
* Categories
* Brands
* Barriers
* Summary

### PDF Repair Report

A human-readable report for one repair.

### PDF Analytics Report

A polished summary of the selected dataset.

### Evidence Package

ZIP containing:

* repair records
* ORDS export
* analytics summary
* evidence files
* manifest
* README

---

# 22. ORDS EXPORT MANIFEST

Where appropriate, generate a manifest describing:

* schema
* ORDS version
* provider
* group
* export date
* record count
* license
* description
* extension fields
* transformations
* category mappings

Keep transformations transparent.

---

# 23. DATA QUALITY

Create a persistent:

**DATA QUALITY**

panel.

Metrics:

* required-field completeness
* category mapping completeness
* unknown outcomes
* missing brand values
* missing ages
* missing barriers for end-of-life records
* duplicate IDs
* questionable dates
* potentially identifying text

Do not combine these into one opaque quality score.

Display the individual dimensions.

---

# 24. PRIVACY

MEND should intentionally avoid collecting personal information about people bringing objects for repair.

Do not include by default:

* owner name
* email
* phone
* home address

Problem notes should warn against recording personal information.

Provide a:

**PRIVACY CHECK**

that identifies possible:

* email addresses
* telephone numbers
* URLs containing personal IDs
* obvious addresses

Flag rather than automatically delete.

---

# 25. DASHBOARD INTERACTIONS

Every chart should act as a filter.

Click:

**Vacuum**

and the records view filters to vacuums.

Click:

**Spare parts unavailable**

and show the underlying End-of-life records.

Click:

**Brand X**

and show its evidence.

Analytics must remain connected to source records.

---

# 26. COMPARE MODE

Allow two cohorts to be compared.

Examples:

**Coffee makers**
vs
**Kettles**

**Brand A**
vs
**Brand B**

**2025**
vs
**2026**

**Group A**
vs
**Group B**

Compare:

* attempt counts
* outcome distributions
* ages
* common problems
* barriers

Always display sample sizes.

Do not imply statistical significance unless a statistical method has actually been performed.

---

# 27. INSIGHT CARDS

Generate descriptive insight cards from the current filtered dataset.

Examples:

**MOST COMMON CATEGORY**

Vacuum — 146 repairs

**MOST COMMON BARRIER**

Spare parts unavailable — 38 records

**AGE PATTERN**

Products marked End of life had a median estimated age of 9.2 years.

**CATEGORY PATTERN**

72% of laptop attempts in this dataset were Fixed or Repairable.

Use language such as:

* "in this dataset"
* "associated with"
* "observed"
* "recorded"

Avoid unsupported causal claims.

---

# 28. FILTER BAR

Maintain a persistent global filter bar:

**Date | Category | Brand | Status | Barrier | Group | Country | Provider**

Display:

**238 of 1,842 repairs**

when filters are active.

Add:

**CLEAR FILTERS**

---

# 29. HOME SCREEN

The home screen should immediately answer:

1. How many objects have we tried to repair?
2. How many were fixed?
3. How many remain repairable?
4. How many reached end of life?
5. What commonly breaks?
6. What commonly prevents repair?
7. What kinds of products are we seeing?
8. How old are they?
9. How complete is our evidence?

Recommended layout:

### Header

MEND

**Repair evidence instrument**

Current project / dataset

Autosave indicator

Dark/light toggle

Easy/Advanced mode

### Primary actions

**NEW REPAIR**

**START SESSION**

**IMPORT**

### Summary cards

Attempts

Fixed

Repairable

End of life

### Main visualization

Repair outcomes over time

### Supporting panels

Categories

Barriers

Product age

Recent repairs

Data quality

---

# 30. ADVANCED MODE

Advanced Mode exposes:

* complete ORDS fields
* MEND extension fields
* category mapper
* import mapper
* data explorer
* detailed analytics
* evidence management
* compliance tools
* organization settings
* export configuration

Easy Mode should never expose this complexity unless requested.

---

# 31. PROJECTS

Support multiple local datasets/projects.

Examples:

* Cumberland Repair Cafe
* MakerSpace Repair Night
* Personal Workshop Repairs
* Appliance Repair Study

Each project contains:

* repair records
* events
* group/provider settings
* mappings
* extension schema
* attachments
* analytics state

Creating a new project must create a genuinely empty dataset.

Sample data must never automatically appear in a real project.

---

# 32. SAMPLE DATA

Include:

**LOAD SAMPLE DATA**

Generate a realistic dataset of at least 100 repair attempts covering:

* numerous categories
* numerous brands
* product ages
* all outcome statuses
* all repair barriers
* several events
* several years

Sample data must be clearly labeled:

**DEMO DATA**

Provide:

**REMOVE SAMPLE DATA**

---

# 33. UI / UX

Follow the Field Instruments design language.

Desktop layout:

* compact header
* collapsible left navigation
* main workspace
* optional contextual right inspector

Navigation:

**HOME**

**REPAIRS**

**SESSION**

**ANALYZE**

**COMPARE**

**DATA**

**EXPORT**

Advanced mode additionally exposes:

**MAPPINGS**

**QUALITY**

**SETTINGS**

Avoid modal overload.

Avoid massive configuration forms.

Progressive disclosure should be used aggressively.

Easy Mode should feel usable without documentation.

---

# 34. MOBILE MODE

Mobile should prioritize field capture.

Bottom navigation:

**HOME**

**+ REPAIR**

**SESSION**

**REPAIRS**

The user should be able to create a complete ORDS repair record on a phone without horizontal scrolling.

Analytics may use simplified layouts on mobile.

---

# 35. ACCESSIBILITY

Provide:

* keyboard navigation
* semantic labels
* visible focus states
* sufficient contrast
* scalable text
* non-color status indicators

Never encode Fixed, Repairable, and End of life using color alone.

---

# 36. LOCAL-FIRST ARCHITECTURE

MEND should work without an account or server.

Use browser storage such as IndexedDB for persistent datasets and attachments.

Autosave changes.

Display a small autosave indicator:

dark = changes pending

lit = safely stored

Do not claim data has been backed up merely because it exists in browser storage.

Provide clear export/backup controls.

---

# 37. IMPORT / EXPORT SAFETY

Import should be non-destructive.

Before committing an import, show:

* records detected
* valid records
* warnings
* errors
* duplicates
* unmapped categories

Options:

**IMPORT VALID**

**REVIEW ISSUES**

**CANCEL**

Keep a record of transformations applied during imports.

---

# 38. VERSIONING

Display prominently:

**MEND v1.0**

Also display:

**ORDS 0.3**

Treat these as independent versions.

MEND's application version changing must not imply that the underlying standard changed.

Structure the ORDS schema and codelists so a future standard revision can be added without rewriting the entire application.

---

# 39. TECHNICAL IMPLEMENTATION

Build as a responsive local-first web application.

Prefer a single self-contained HTML application where practical.

Use:

* HTML
* CSS
* vanilla JavaScript
* IndexedDB
* SVG/Canvas for charts where practical
* SheetJS for XLSX import/export
* jsPDF or equivalent for PDF reports
* JSZip for evidence packages where needed

Avoid frameworks unless they provide a clear technical advantage.

External libraries should degrade gracefully where possible.

Architecture should separate:

1. ORDS schema
2. MEND extension schema
3. storage
4. validation
5. analytics
6. presentation
7. import/export

Do not scatter ORDS constants through UI code.

---

# 40. ANALYTICS ENGINE

Calculate analytics locally.

Provide reusable aggregation functions for:

* outcome
* category
* brand
* age
* problem tag
* barrier
* date
* event
* group
* provider
* country

All analytics must honor the current filter context.

Do not hard-code demo analytics.

---

# 41. TRANSPARENCY

For each metric provide a tooltip explaining how it was calculated.

Example:

**Fixed Rate**

"Fixed repairs divided by records with a known repair outcome."

For derived insights provide:

**VIEW RECORDS**

so users can inspect the evidence behind the result.

---

# 42. EMPTY STATES

Do not populate the real application with fake repair data.

When empty, Home should say:

# NO REPAIRS YET

Record a repair attempt or import an existing Open Repair dataset.

Buttons:

**NEW REPAIR**

**START SESSION**

**IMPORT DATA**

**LOAD SAMPLE DATA**

---

# 43. DESIGN PHILOSOPHY

The instrument should feel like:

a field notebook

*

a repair bench log

*

a research dataset

*

an evidence dashboard.

It should not feel like enterprise asset-management software.

Prefer:

* clear typography
* compact controls
* strong hierarchy
* large primary actions
* minimal ornamentation
* excellent dark/light contrast
* charts designed for interpretation rather than decoration

---

# 44. IMPORTANT ANALYTICAL PRINCIPLE

Do not equate:

**Fixed rate = Repairability**

A repair outcome can be affected by:

* repairer expertise
* available tools
* spare parts
* available information
* cost
* event time
* product age
* product design
* condition of the individual item

MEND should expose these dimensions rather than collapsing them into a single product repairability score.

---

# 45. KEY FEATURE

The signature feature is:

# REPAIR LANDSCAPE

An interactive overview answering:

**What are we repairing, what is breaking, what can we fix, and what is stopping us?**

Combine:

* product categories
* repair outcomes
* age
* problem patterns
* barriers

Users can move from a high-level trend directly to the individual repair records that produced it.

The visualization should make systemic patterns visible without hiding uncertainty or small sample sizes.

---

# 46. SECOND SIGNATURE FEATURE

# BARRIER MAP

A visualization showing:

**Product Category → Problem → Outcome → Barrier**

Example:

Coffee Maker
→ Heating problem
→ End of life
→ Spare parts unavailable

Laptop
→ Power problem
→ Repairable
→ no End-of-life barrier

Vacuum
→ Mechanical failure
→ End of life
→ No way to open product

Allow users to explore these chains interactively and immediately inspect supporting repair records.

---

# 47. DEVELOPMENT ROADMAP

Structure development so future releases can add capability without redesigning the application.

### v1.0

* ORDS repair capture
* Easy Mode
* repair records
* sessions
* local persistence
* standard CSV import/export
* basic dashboard
* filters
* dark/light mode

### v1.1–v1.4

* full analytics
* category mapping
* data quality
* compliance checker
* richer import mapping

### v1.5–v1.9

* repair evidence
* problem tagging
* parts/actions
* advanced analytics
* compare mode
* reports

### v2.0

Complete repair evidence and analytics platform.

### Future

Potential additions:

* public Open Repair dataset import
* QR repair-record handoff
* repair-event kiosk mode
* collaborative datasets
* anonymized dataset publication
* longitudinal product studies
* spare-parts availability analysis
* repair manual/resource links
* external repairability datasets

These must remain modular and should not compromise the simple v1.0 capture workflow.

---

# 48. FINAL PRODUCT TEST

A first-time user at a repair cafe should be able to:

1. Open MEND.
2. Start an event.
3. Select "Coffee maker."
4. Enter the brand.
5. Estimate its age.
6. Enter "Machine powers on but does not heat."
7. Attempt the repair.
8. Mark it End of life.
9. Select "Spare parts not available."
10. Save the repair.

in roughly a minute without reading documentation.

Later, an analyst should be able to use the same record to investigate:

* coffee-maker repair outcomes
* heating-related failures
* spare-parts barriers
* brand patterns
* age at failure
* changes over time

without changing or re-entering the original evidence.

That connection between **easy field capture** and **credible aggregate evidence** is the central purpose of MEND.
