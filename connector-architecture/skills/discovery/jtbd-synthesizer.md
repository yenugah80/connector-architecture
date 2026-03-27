# JTBD Interview Synthesizer

**Stage:** Discovery
**Framework:** Jobs-to-be-Done (Moesta-Christensen protocol)
**Connectors:** Reads from transcript source → Outputs structured data for Notion, Confluence, or downstream skills

---

## Why This Skill Exists

Raw interview transcripts are rich but messy. PMs spend hours highlighting, tagging, and synthesizing. This skill applies the JTBD protocol structurally — extracting functional, emotional, and social jobs, generating outcome statements in the correct format, and scoring opportunities by importance-satisfaction gap.

### What you'll learn by using it

The JTBD framework separates what users *say they want* (features) from what they're *actually trying to accomplish* (jobs). The distinction matters because features are solutions — and premature solutions kill good products. Jobs are stable over time. Solutions change. A PM who thinks in jobs builds products that outlast trends.

---

## Prompt Blueprint

```
SITUATION:
Product: [YOUR PRODUCT — one sentence describing what it does].
Target segments: [2-3 user segments you're investigating].
Strategic context: [What question prompted this research?
What decision will these findings inform?].
Interview source: [Number of interviews, who was interviewed,
time period].

Transcripts:
[PASTE RAW TRANSCRIPTS OR KEY EXCERPTS BELOW]

---

OBJECTIVE:
Analyze these transcripts using the Jobs-to-be-Done framework
(Moesta-Christensen protocol). Extract:

1. FUNCTIONAL JOBS — what users are trying to accomplish
   (tasks, goals, processes they want to complete)

2. EMOTIONAL JOBS — how they want to feel during and after
   (confident, relieved, in control, not anxious)

3. SOCIAL JOBS — how they want to be perceived by others
   (competent, responsible, modern, thorough)

4. OUTCOME STATEMENTS — for each job, generate outcomes in
   the format: [Direction] + [Metric] + [Object of Control]
   Examples:
   - "Minimize the time it takes to reconcile monthly expenses"
   - "Reduce the likelihood of missing a compliance deadline"
   - "Increase confidence that the data is accurate"

5. HIRING/FIRING CRITERIA — what caused users to adopt their
   current solution (hiring) and what frustrations push them
   toward switching (firing)

6. OPPORTUNITY SCORES — for each outcome, estimate:
   - Importance (1-10): how much users care
   - Satisfaction (1-10): how well current solutions deliver
   - Opportunity = Importance + (Importance - Satisfaction)
   Scores above 12 indicate underserved outcomes.

ARCHITECTURE:
Structure your output in clearly labeled sections:

### Job Map
Table format: Job Type | Job Statement | Related Outcomes

### Outcome Scoreboard
Table format: Outcome | Importance | Satisfaction | Opportunity
Score | Segment

### Hiring & Firing Criteria
Two columns: What made them switch TO current solution |
What's pushing them to switch AWAY

### Top 5 Underserved Outcomes
Ranked by opportunity score. For each, include:
- The outcome statement
- Supporting evidence (direct reference to transcript moments)
- Which segment feels this most acutely

### Surprises
Findings that contradict our existing assumptions or reveal
something unexpected. Minimum 2.

Tag every insight with:
- confidence_level: high / medium / low
- evidence_source: which transcript(s) support it
- segment: which user segment it applies to

REVIEW:
After your analysis:
1. Flag any outcome scored "high opportunity" where the
   supporting evidence is thin (fewer than 2 transcript
   references). Explain what additional validation is needed.
2. Identify the single riskiest assumption in your analysis —
   the one where being wrong would most change the priorities.
3. Note which jobs or outcomes might be artifacts of how
   questions were asked rather than genuine user needs.
```

---

## Connector Notes

**Output → Notion:** The Job Map and Outcome Scoreboard translate directly into Notion database rows. Use the Notion connector spec to map: Job Statement → Title, Job Type → Select property, Opportunity Score → Number property, Confidence → Select property.

**Output → Downstream Skills:** The Top 5 Underserved Outcomes section is designed as direct input to the `Opportunity Prioritization Engine` skill in `/skills/strategy/`.

---

## When to Use This vs. Other Discovery Skills

- **You have interview transcripts** → Use this skill
- **You have behavioral/analytics data** → Use `Behavioral Signal Analyzer`
- **You have a mix of both** → Run both, then use `Signal-to-Noise Filter` to reconcile
