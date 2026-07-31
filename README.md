# MEND v2.0

**Repair evidence instrument**  
**ORDS 0.3**

MEND v2.0 is the workflow-consolidation release. It keeps the ORDS standards layer separate from optional MEND evidence while making the complete workflow feel like one instrument rather than a collection of modules.

## Run

Open `MEND-v2.0.html` in a modern browser. No account or server is required for normal use.

## v2.0 consolidation

- Easy Mode now exposes the capture workflow first: Home, New Repair, Session, and Repairs. Analyst/admin modules move behind Advanced Mode.
- Saving a repair outside Session Mode now gives an explicit next step: New Repair, Add Evidence, or View Record. Session Mode stays optimized for rapid repeated capture.
- Repair detail shows the shared Capture → Diagnose → Attempt → Outcome → Analyze → Share workflow.
- Evidence editing uses progressive disclosure instead of one long form. Observe/Diagnose and Attempt/Action stay prominent; object details, parts, timeline, and files expand as needed.
- Local persistence feedback now includes approximate project size and attachment size.
- Project JSON and Evidence Package exports are treated as durable backup events; MEND warns when local changes are newer than the last backup.
- v1.x data migrates idempotently into data schema version 2. ORDS fields remain unchanged.
- Mobile gains a compact Tools control for mode switching, analytics, import/export, and storage status without expanding the bottom capture navigation.
- Keyboard/accessibility pass: skip link, dialog state, focus movement, Escape handling, Ctrl/Cmd+S to save a repair, and N to start a new repair when not typing.

## ORDS boundary

MEND v2.0 does not add new ORDS fields or reinterpret ORDS values. Diagnosis, observations, actions, parts, tools, timelines, files, UI state, backup metadata, and workflow state remain MEND metadata/extensions. ORDS CSV continues to contain only the standards layer.

## Data safety

IndexedDB/browser storage is persistence, not backup. Export a Full MEND Project JSON or Evidence Package ZIP for durable copies. The top-bar storage indicator shows approximate local project size, and MEND flags projects changed after their last recorded backup export.

## Files

- `MEND-v2.0.html` — standalone application
- `README.md` — release guide
- `CHANGELOG.md` — release changes
- `ROADMAP.md` — milestones after v2.0
- `SPECIFICATION.md` — original build specification
