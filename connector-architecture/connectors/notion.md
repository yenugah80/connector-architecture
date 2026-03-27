# Notion Connector

**Bridge between AI skills and Notion databases/docs.**

---

## Read Layer

Notion is most commonly used as the destination for discovery and strategy outputs. Before generating, pull:

- Existing research database entries (to avoid duplicating insights)
- Current strategy doc contents (to maintain consistency)
- Team wiki structure (to match organizational patterns)

---

## Write Layer — Common Mappings

### Discovery Outputs → Notion Database

| Skill Output | Notion Property | Type |
|---|---|---|
| Job Statement / Insight | Title | Title |
| Job Type (Functional/Emotional/Social) | Type | Select |
| Opportunity Score | Score | Number |
| Confidence Level | Confidence | Select (High/Medium/Low) |
| User Segment | Segment | Multi-select |
| Evidence Source | Source | Text |
| Related Outcomes | Relation | Relation to Outcomes DB |

### Strategy Outputs → Notion Page

Strategy narratives (PRFAQs, trade-off matrices) map to Notion pages with toggle blocks for each section. Use Notion's heading structure:

```
# [Strategy Title]
## Press Release (Future State)
## FAQ — Customer
## FAQ — Internal
## Anti-Strategy: What We're NOT Doing
## Open Questions
```

---

## Calibration

Track which Notion properties PMs add after initial import. Common additions: "Status" (tracking whether an insight has been acted on), "Owner" (who's responsible), "Sprint" (when it's being addressed). Add these to skill Architecture over time.
