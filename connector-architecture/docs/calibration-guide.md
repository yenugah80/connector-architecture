# Calibration Guide

**How to set up Feedback Loops so skills learn how your team works.**

---

## The Principle

AI doesn't know your team. It doesn't know your engineering lead wants technical constraints in every story. It doesn't know your PM always adds a risk section. It doesn't know your org structures roadmaps by customer segment.

Calibration is the process of teaching it — not through configuration files, but through observation. When a PM edits AI output, that edit is a signal. Capture enough signals and the skill adapts.

---

## The Calibration Cycle

```
Generate → PM Reviews → PM Edits → Capture Edits → Update Skill → Repeat
                                         │
                                         ▼
                              Pattern emerges after 3-5 cycles
                                         │
                                         ▼
                              Update the skill's ARCHITECTURE
                              section to reflect the pattern
```

---

## What to Watch For

### After Each Sprint

Review AI-generated artifacts that were edited before use. Ask:

| Question | If Yes → Calibration Action |
|---|---|
| Did the PM add a section that wasn't in the output? | Add that section to the skill's Architecture |
| Did the PM consistently rewrite the same type of field? | Adjust the Objective to match the preferred style |
| Did the PM change the detail level (more or less)? | Tune the Architecture's detail specification |
| Did the PM reclassify labels or tags? | Update the label mapping in the connector |
| Did the PM split stories the AI kept together? | Lower the complexity threshold for "suggest splitting" |
| Did the PM merge stories the AI separated? | Raise the threshold for story independence |

### After Each Quarter

Zoom out. Ask:

- Which skills produce output that gets used with minimal edits? (These are well-calibrated.)
- Which skills produce output that gets heavily rewritten? (These need attention.)
- Are there recurring edits across multiple PMs? (That's a systemic calibration gap, not individual preference.)

---

## How to Apply Calibrations

Calibration changes go into the skill's `ARCHITECTURE` section. Examples:

**Before calibration:**
```
ARCHITECTURE:
Output as numbered story blocks with all fields populated.
```

**After observing that the team always adds a "Technical Notes" section:**
```
ARCHITECTURE:
Output as numbered story blocks with all fields populated.
Include a TECHNICAL NOTES field after Edge Cases with
implementation hints relevant to our stack ([YOUR STACK]).
```

**After observing that the PM prefers concise acceptance criteria:**
```
ARCHITECTURE:
Acceptance criteria: exactly 3 per story. Each criterion
must be one sentence. No compound Given/When/Then clauses.
```

---

## Calibration Is Never Done

Teams evolve. Priorities shift. New PMs join. The calibration cycle is continuous — not a one-time setup.

The goal isn't a "perfectly calibrated" system. The goal is a system that's always getting closer to how your team actually works. That compounding improvement is the entire point of the Connector Architecture.
