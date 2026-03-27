# Opportunity Prioritization Engine

**Stage:** Strategy
**Framework:** Weighted RICE variant (Reach × Impact × Alignment × Timing / Effort)
**Connectors:** Reads from discovery skill outputs → Outputs ranked list for roadmapping skills

---

## Why This Skill Exists

Standard RICE is a good starting point but it misses two things that consistently matter in real prioritization decisions: strategic alignment (does this serve what we committed to this quarter?) and timing (is there a competitive, seasonal, or technical window that makes now better than later?). This skill adds both as weighted factors.

### What you'll learn by using it

Prioritization isn't math — it's structured argumentation. The numbers create a starting point for conversation, not a final answer. The most useful part of any prioritization exercise isn't the ranking itself. It's the moment when the ranking surprises you, because that surprise reveals an assumption you hadn't examined.

---

## Prompt Blueprint

```
SITUATION:
Product: [YOUR PRODUCT].
This quarter's strategic bets:
  1. [BET 1 — one sentence]
  2. [BET 2 — one sentence]
  3. [BET 3 — one sentence, or "None beyond the first two"]

Current constraints:
  - Engineering capacity: [AVAILABLE WEEKS OR POINTS]
  - Key dependencies: [ANYTHING THAT LIMITS WHAT YOU CAN BUILD]
  - Recent context: [ANYTHING THAT SHIFTS PRIORITIES — a
    competitor launch, a customer escalation, a metric drop]

Discovery input:
[PASTE OUTPUT FROM JTBD SYNTHESIZER, BEHAVIORAL SIGNAL
ANALYZER, OR MANUAL RESEARCH SUMMARY. The more structured
this input is, the better the prioritization output.]

---

OBJECTIVE:
Prioritize the opportunities using this weighted framework:

  Reach     (1-10) — How many users in our target segment
                     face this problem? Prefer quantitative
                     estimates where available.

  Impact    (1-10) — If solved, which metric moves and by
                     roughly how much? Be specific: "Reduces
                     churn by ~2pp" not "improves retention."

  Alignment (1-10) — How directly does this serve one of our
                     stated quarterly bets? 10 = core to Bet 1.
                     1 = interesting but off-strategy.

  Timing    (1-10) — Is there a window that makes now better
                     than later? Competitive threat, seasonal
                     demand, technical foundation just shipped,
                     partner deadline. 5 = no timing pressure.
                     10 = window closes this quarter.

  Effort    (1-10) — Engineering weeks including dependencies,
                     design, QA. Account for complexity and
                     unknowns. Higher = more effort.

  Score = (Reach × Impact × Alignment × Timing) / Effort

---

ARCHITECTURE:
Output in three sections:

### Ranked Opportunities
Table: Rank | Opportunity | R | I | A | T | E | Score | 1-line rationale

### Why #1 Beats #2
3-4 sentences explaining the trade-off the scoring reflects.
Name what #1 sacrifices compared to #2 and why that trade-off
is acceptable given current strategy.

### One Risk Worth Discussing
A single paragraph identifying the biggest risk in the top-
ranked opportunity. Not a reason to avoid it — a reason to
have a conversation before committing.

---

REVIEW:
1. Sensitivity check: which single score, if adjusted by ±2
   points, would change the top ranking? Name it and explain
   why it's assumption-dependent.
2. Identify any opportunity scored low on Alignment that you
   suspect the team will want to pursue anyway. Note the
   tension — this is where strategy discipline gets tested.
3. Check: is there an opportunity with a high Timing score
   that's being dragged down by Effort? If so, flag it as
   a candidate for a scoped-down version.
```

---

## Chaining

**Upstream:** Best when fed structured output from `JTBD Interview Synthesizer` or `Behavioral Signal Analyzer`. Can also accept manually written opportunity descriptions.

**Downstream:** The top-ranked opportunity feeds directly into `Strategy Narrative Builder` (PRFAQ generation) or `Quarterly Theme Builder` (roadmap theming).
