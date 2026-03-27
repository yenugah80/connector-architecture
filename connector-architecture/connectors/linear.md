# Linear Connector

**Bidirectional bridge between AI skills and Linear.**

---

## Read Layer (Read-Before-Write)

Before generating output, skills that target Linear should pull current state.

### What to read

| Data Point | Why It Matters |
|---|---|
| Active sprint items | So new stories don't duplicate or conflict with committed work |
| Sprint capacity (remaining points) | So the Sprint Fit Assessment is grounded in reality |
| Existing epics | So generated stories link to the right parent |
| Label taxonomy | So generated labels match your team's existing vocabulary |
| Team members + assignments | So capacity modeling accounts for who's available |

### How to read (manual, until API integration)

For now, the Read layer is manual — copy the relevant state into the skill's `SITUATION` block. Format:

```
Already committed this sprint:
  - [TITLE] — [STATUS] — [POINTS] — [ASSIGNEE]
  - [TITLE] — [STATUS] — [POINTS] — [ASSIGNEE]

Available capacity: [X] points of [Y] total
Active epics: [EPIC 1], [EPIC 2], [EPIC 3]
Labels in use: [LABEL 1], [LABEL 2], [LABEL 3]
```

Future versions: Linear API integration to auto-pull this context. See the [Linear API docs](https://developers.linear.app/docs) for the relevant endpoints (`issues`, `cycles`, `teams`).

---

## Write Layer (Structured Handoff)

### Field Mapping

| Skill Output | Linear Field | Type | Notes |
|---|---|---|---|
| Title | Title | String | Direct map. Keep under 80 chars. |
| User Story | Description | Markdown | Prefix with `**User Story:**` |
| Acceptance Criteria | Description (appended) | Markdown checklist | Format as `- [ ] Given... When... Then...` |
| Complexity | Estimate | Number | Map: S=1, M=3, L=5. Adjust to your team's pointing scale. |
| Labels | Labels | String[] | Use existing labels. Create new ones only if the taxonomy gap is clear. |
| Epic | Parent Issue or Project | Relation | Must match an existing epic identifier. |
| Dependencies | Relations (blocked by) | Relation[] | Link to specific Linear issue IDs. |
| Edge Cases | Description (appended) | Markdown | Section header: `**Edge Cases:**` followed by bullet list. |

### Description Template

The full Linear issue description, assembled from skill output:

```markdown
**User Story:**
As a [persona], I want [action], so that [outcome].

**Acceptance Criteria:**
- [ ] Given [precondition], when [action], then [result]
- [ ] Given [precondition], when [action], then [result]
- [ ] Given [precondition], when [action], then [result]

**Edge Cases:**
- What happens when [unusual condition 1]?
- What happens when [unusual condition 2]?

**Complexity rationale:** [One sentence from skill output]

**Dependencies:** [List or "None"]
```

---

## Calibration Layer (Feedback Loops)

### What to capture

When a PM edits an AI-generated Linear issue, log:

| Edit Type | Signal | Calibration Action |
|---|---|---|
| Rewrites description | Voice/detail mismatch | Adjust description detail level in skill |
| Adds fields | Missing information | Add field to skill output Architecture |
| Changes labels | Taxonomy mismatch | Update label mapping |
| Adjusts points | Complexity miscalibration | Refine S/M/L definitions in skill |
| Adds acceptance criteria | Insufficient specificity | Increase criteria count in skill |
| Splits a story | Story too large | Lower the "L" threshold in skill |

### How to capture (manual, until automation)

After each sprint, review AI-generated issues that were edited. Note the pattern. Update the relevant skill's `ARCHITECTURE` section to reflect what the team actually needs.

This is the compounding mechanism. Each cycle of generate → edit → learn makes the next cycle's output closer to what the team would write themselves.
