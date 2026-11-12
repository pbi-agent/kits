## Power BI kit

- Load the `powerbi` skill before creating, editing, or reviewing a PBIP project, semantic model, report, or visual.
- Load the `powerbi-audit` skill to audit a PBIP or TMDL project; keep `AUDIT-REPORT.md` and `AUDIT-TODO.md` in step with each other.
- Use `/plan` before multi-file model or report changes, `/execute` to apply them, and `/review` to check the diff.
- Delegate locating tables, measures, pages, and visuals in large projects to the `explorer` sub-agent.
