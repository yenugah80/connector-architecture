# User Story Generator

**Stage:** Execution
**Framework:** User Story Mapping + Given/When/Then acceptance criteria
**Connectors:** Reads from Linear/Jira (existing backlog) → Outputs structured stories ready to push

---

## Why This Skill Exists

This is the skill that started the entire architecture. I watched a PM spend forty minutes reformatting AI-generated stories into Linear. The output was good. The format was wrong. That's an engineering problem, not a thinking problem.

This skill generates stories in a structure that maps directly to project management tool schemas — every field populated, consistent format, ready to push without reformatting.

### What you'll learn by using it

Good user stories aren't feature descriptions. They're behavioral hypotheses: "We believe that [persona] will [action] because [motivation], and we'll know it worked when [measurable outcome]." The acceptance criteria aren't a checklist — they're a contract between PM and engineer about what "done" actually means. The Given/When/Then format forces specificity that English prose hides.

---

## Prompt Blueprint

```
SITUATION:
Product: [YOUR PRODUCT].
Target users: [PRIMARY SEGMENTS].
Current sprint: [SPRINT NUMBER AND DATES].
Team capacity: [AVAILABLE STORY POINTS THIS SPRINT].
Already committed this sprint:
  - [ITEM 1 — title, status, points]
  - [ITEM 2 — title, status, points]
  - [ITEM 3 — title, status, points]
  [Add more as needed — or note "Pull from Linear/Jira"]

Feature/opportunity context:
[WHAT ARE THESE STORIES FOR? Paste the opportunity description,
PRFAQ excerpt, or strategy brief that these stories serve.]

---

OBJECTIVE:
Generate user stories for the described feature/opportunity.

Each story must follow this exact structure:

  TITLE:         [Verb] + [Object] + [Context]
                 e.g., "Filter dashboard by date range"

  USER STORY:    As a [specific persona],
                 I want to [concrete action],
                 so that [measurable or emotional outcome].

  ACCEPTANCE CRITERIA (3-5 per story):
                 Given [precondition],
                 When [action taken],
                 Then [expected result].

  COMPLEXITY:    S / M / L
                 [One sentence explaining why — what makes
                 this simple or hard]

  LABELS:        [feature-area], [user-segment], [priority-tier]

  EPIC:          [Parent epic name]

  DEPENDENCIES:  [List specific stories or systems this depends
                 on, or "None"]

  EDGE CASES:    2-3 scenarios where this story breaks or
                 behaves unexpectedly. Format:
                 "What happens when [unusual condition]?"

---

ARCHITECTURE:
- Output as numbered story blocks (Story 1, Story 2, etc.)
- Every field populated — no "TBD" or empty fields
- Consistent field order across ALL stories
- No narrative prose between stories
- Stories should be independent where possible (minimal
  cross-story dependencies)
- Size stories to fit within a single sprint — if a story
  feels larger than "L", suggest how to split it

After all stories, include:

DEPENDENCY MAP:
Show which stories depend on others.
Format: "Story 3 → blocked by Story 1 (needs API endpoint)"

SPRINT FIT ASSESSMENT:
Given the committed items and team capacity listed above,
can these stories fit in the current sprint? If not,
recommend which to defer and why.

---

REVIEW:
1. Flag any story where acceptance criteria feel underspecified
   — where an engineer would need to come back with questions.
   Suggest what's missing.
2. Identify the single story that carries the most technical
   risk and explain why.
3. Check: does every story's "so that" clause connect to a
   measurable outcome? If any are vague ("so that it's better"),
   rewrite them.
```

---

## Connector Spec: Linear

When pushing output to Linear, map fields as follows:

| Skill Output Field | Linear Field | Notes |
|---|---|---|
| Title | Issue Title | Direct map |
| User Story | Issue Description | Prefix with "**User Story:**" |
| Acceptance Criteria | Description (appended) | Format as checklist items |
| Complexity | Estimate | S=1, M=3, L=5 (adjust to your team's scale) |
| Labels | Labels | Create if they don't exist |
| Epic | Parent Issue / Project | Map to existing epic or create |
| Dependencies | Relation (blocked by) | Link to specific issue IDs |
| Edge Cases | Description (appended) | Section header: "**Edge Cases:**" |

## Connector Spec: Jira

| Skill Output Field | Jira Field | Notes |
|---|---|---|
| Title | Summary | Direct map |
| User Story | Description | Use Jira markdown formatting |
| Acceptance Criteria | Acceptance Criteria field or Description | Depends on Jira config |
| Complexity | Story Points | S=1, M=3, L=5 |
| Labels | Labels | Direct map |
| Epic | Epic Link | Must reference existing epic key |
| Dependencies | Issue Links (is blocked by) | Requires issue keys |

---

## Chaining

**Upstream:** This skill works best when fed by `Opportunity Prioritization Engine` or `Strategy Narrative Builder` output. The "[Feature/opportunity context]" field is where you paste their output.

**Downstream:** Stories feed into `QA Scenario Generator` (auto-generates test cases from acceptance criteria) and `Rollout Sequence Planner` (sequences stories into phased releases).
