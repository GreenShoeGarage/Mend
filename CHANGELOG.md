# MEND Changelog

## v1.4

### Standards architecture
- Added centralized ORDS 0.3 field registry and codelists.
- Added explicit ORDS, MEND extension, and provenance layers to records.
- Added migration support for v1.0 project records.
- Added valid ISO alpha-3 country checking.
- Added category/name-ID consistency checking.
- Added stricter date and product-age validation.

### Analytics
- Expanded Repair Landscape metrics and dimensions.
- Added partner-category, product-age-band, and country analysis.
- Added descriptive insight cards.
- Kept Unknown outcomes visible.
- Added more source-record drilldowns.

### Category mapping
- Added Advanced Mode Category Mapper.
- Added suggestions, explicit approval, unresolved state, mapping history, and bulk application.
- Partner category source values are never overwritten.

### Data quality / Standard Check
- Split Data Valid, Export Ready, and Publication Ready states.
- Added separate quality dimensions rather than a composite score.
- Added explicit publication license and public URL settings.

### Import
- Added generic source-column mapping workspace.
- Added import aliases and saved mapping presets.
- Added CSV, JSON array, XLSX/XLS, and MEND project paths.
- Added source-row provenance and transformation logs.
- Added import history.
- Added native XLSX ZIP/XML parsing with lazy SheetJS fallback.

### Data integrity
- Editing is atomic; original records are preserved until successful save.
- ORDS CSV export is sourced from the explicit ORDS layer.

## v1.0
- ORDS repair capture
- Easy Mode
- Repair records
- Session Mode
- Local persistence
- ORDS CSV import/export
- Basic dashboard and filters
- Dark/light mode
- Multiple projects
- Opt-in demo dataset
