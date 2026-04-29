---
title: "Latex-Archive — Entity Schemas"
created: 2026-04-27
updated: 2026-04-27
---

# Entity Schemas

Schemas are validated against seed entries during Phase 5 setup. Adjust based on what seed entries reveal.

## persona

```yaml
---
title: "<stage name>"
type: persona
country: <iso>
era: [<decade>, ...]
active: <year>-<year>
publications: [[<publication name>]]
events: [[<event name>]]
photographers: [[<photographer name>]]
sources: [<url>, <citation>]
status: draft | sourced | canonical
---
```

## publication

```yaml
---
title: "<publication title>"
type: publication
publisher: "..."
country: <iso>
era: [<decade>, ...]
issues: <number>
years_active: <year>-<year>
sources: [<url>, <citation>]
status: draft | sourced | canonical
---
```

(other entity types: see `meta/decisions.md` Phase 5 entries for evolutions)
