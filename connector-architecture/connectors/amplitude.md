# Amplitude Connector

**Read-only bridge. AI skills pull behavioral data context from Amplitude.**

---

## Read Layer

Amplitude is a data source, not a destination. Skills read from it — they don't write to it.

### What to Pull

| Data Type | Used By Skills | Format for Skill Input |
|---|---|---|
| Funnel conversion rates | Funnel Friction Detector | Step-by-step conversion: Step 1 (X%) → Step 2 (Y%) → ... |
| Retention curves | Retention Pattern Mapper | Day 1: X%, Day 7: Y%, Day 30: Z% by cohort |
| Feature adoption rates | Feature Adoption Tracker | Feature: [name], Adopted: X% of MAU, Time to adopt: Y days |
| Behavioral cohort data | Cohort Behavior Analyzer | Cohort definition + key metric differences |
| Event frequency patterns | Behavioral Signal Analyzer | Top events by frequency, segmented by user type |

### Manual Read Format

Until API integration, export or summarize the relevant data and paste it into the skill's `SITUATION` block:

```
Funnel: Signup → Onboarding → First Value Action → Retained
  Signup → Onboarding: 72%
  Onboarding → First Value: 41%
  First Value → Day 7 Retained: 58%

Top behavioral segments:
  Power users (>5 sessions/week): 12% of base, 67% of revenue
  Casual users (1-2 sessions/week): 54% of base, 22% of revenue
  At-risk (<1 session/week): 34% of base, 11% of revenue
```

---

## Why Read-Only

Amplitude is an analytics platform. Its data model is event-based and append-only. AI skills consume this data to ground their analysis in reality — they don't write back to it. The output of analysis skills (hypotheses, experiment plans, diagnostic reports) goes to Notion, Linear, or Slack via their respective connectors.
