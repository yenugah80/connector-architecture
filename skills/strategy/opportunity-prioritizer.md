# Opportunity Prioritizer

Turns research findings into prioritized decisions using a weighted RICE variant without losing the reasoning along the way.

## Prompt Blueprint

Copy and paste this directly into Claude or ChatGPT:

```text
SITUATION:
Product: [PRODUCT]. This quarter's strategic bets: [LIST 2-3].
Discovery input: [PASTE INTERVIEW SUMMARIES, BEHAVIORAL
PATTERNS, OR OPPORTUNITY SCORES FROM RESEARCH].

OBJECTIVE:
Prioritize using a weighted RICE variant:
  Reach     - users in target segment affected
  Impact    - which metric moves, by how much
  Alignment - fit with this quarter's strategic bets
  Timing    - competitive/seasonal/technical window
  Effort    - engineering weeks including dependencies
  Score = (Reach × Impact × Alignment × Timing) / Effort

ARCHITECTURE:
Output a ranked table: Rank | Opportunity | Score | One-line
rationale. Below it, write 3-4 sentences explaining why #1
outranks #2 - name the trade-off the scoring reflects.
End with one risk worth discussing before committing.

REVIEW:
Identify which input score is most assumption-dependent.
If adjusting it by ±20% changes the ranking, flag it.
```
