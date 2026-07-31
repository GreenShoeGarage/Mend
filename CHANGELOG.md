# MEND Changelog

## v2.0

### Workflow consolidation
- simplified Easy Mode navigation
- explicit post-save next-step screen
- continuous Capture → Diagnose → Attempt → Outcome → Analyze → Share workflow cues
- rapid Session Mode remains one-save-to-next-repair

### Evidence UX
- progressive-disclosure evidence editor
- evidence summary counts
- sticky save actions
- direct “Continue Repair Evidence” action from records

### Storage + backup
- approximate project and attachment storage usage
- backup status panel
- project-modified and last-backup metadata
- project JSON and Evidence Package exports mark a durable backup event
- backup recommendation when local changes are newer

### Migration + reliability
- data schema version 2
- idempotent v1.x migration and shape normalization
- boolean/array normalization for extension evidence
- existing ORDS layer and codelists unchanged

### Mobile + accessibility
- mobile Tools menu
- skip link and focus handling
- dialog/drawer accessibility state
- keyboard shortcuts: N for new repair; Ctrl/Cmd+S for save

### Cleanup
- advanced analytics/admin surfaces no longer clutter Easy Mode navigation
- storage feedback no longer implies browser persistence is backup
