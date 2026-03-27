# User Story Generator

This skill turns abstract definitions and discovery insights into deeply structured user stories ready for immediate ingestion into project tools like Linear or Jira.

## Prompt Blueprint

Copy and paste this directly into Claude or ChatGPT:

```text
SITUATION:
You are generating user stories for [PRODUCT].
Target users: [SEGMENTS].
Current sprint: [NUMBER], capacity: [POINTS].
Already committed: [TOP 5-8 EXISTING ITEMS WITH STATUS].

OBJECTIVE:
Generate stories for [FEATURE/OPPORTUNITY].
Each story must follow this exact structure:
  Title:        [Verb] + [Object] + [Context]
  User Story:   As a [persona], I want [action] so that [outcome]
  Acceptance:   3-5 criteria in Given / When / Then format
  Complexity:   S / M / L with one-line rationale
  Labels:       [feature-area], [user-segment], [priority-tier]
  Epic:         [Parent epic name]
  Dependencies: [List or "None"]
  Edge Cases:   2-3 scenarios where this story breaks

ARCHITECTURE:
Output as numbered blocks. Every field populated. Consistent
field order across all stories. No prose between stories.

REVIEW:
After all stories, include a Dependencies Map showing which
stories block others. Flag any story where the acceptance
criteria feel thin and suggest what's missing.
```
