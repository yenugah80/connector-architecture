# Jira Connector

**Bidirectional bridge between AI skills and Jira.**

---

## Read Layer

Pull from Jira before generating output:

- Active sprint issues (summary, status, story points, assignee)
- Sprint capacity and velocity (last 3 sprints average)
- Epic structure and hierarchy
- Custom field taxonomy (labels, components, fix versions)
- Board configuration (columns, WIP limits)

### Manual Read Format

```
Active sprint: [SPRINT NAME]
Committed items:
  - [KEY] [SUMMARY] — [STATUS] — [POINTS] — [ASSIGNEE]
  - [KEY] [SUMMARY] — [STATUS] — [POINTS] — [ASSIGNEE]

Velocity (3-sprint avg): [X] points
Active epics: [EPIC-1 NAME], [EPIC-2 NAME]
Components: [COMPONENT LIST]
```

---

## Write Layer — Field Mapping

| Skill Output | Jira Field | Notes |
|---|---|---|
| Title | Summary | Direct map |
| User Story | Description | Jira wiki markup or Markdown (depends on instance) |
| Acceptance Criteria | Custom field or Description | Many teams use a dedicated AC field — check your config |
| Complexity | Story Points | S=1, M=3, L=5 |
| Labels | Labels | Direct map |
| Epic | Epic Link | Requires epic key (e.g., PROJ-42) |
| Dependencies | Issue Links (is blocked by) | Requires issue keys |
| Edge Cases | Description (appended) | Under `h3. Edge Cases` header |

---

## Calibration Layer

Same approach as Linear connector. Review PM edits after each sprint. Update skill Architecture to match team preferences. Common Jira-specific calibrations:

- Teams using Components instead of Labels → remap the Labels field
- Teams with custom Definition of Done fields → add to skill output
- Teams requiring Technical Notes → add a section in Architecture
