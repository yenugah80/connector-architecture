# Decision Chains

**How to compose skills into end-to-end workflows.**

---

## The Idea

Individual skills solve individual problems. Decision Chains solve the spaces *between* problems — the handoff from research to strategy, from strategy to execution, from execution to measurement.

A Decision Chain is a defined sequence of skills where each skill's output feeds into the next skill's input. The AI handles the transformation between stages. Humans handle the judgment at each stage.

---

## Chain 1: Discovery → Sprint

The most commonly used chain. Takes raw research and produces sprint-ready stories.

```
┌──────────────────────┐
│  JTBD Synthesizer    │  ← Input: interview transcripts
│  /discovery/jtbd-    │
│  synthesizer.md      │
└──────────┬───────────┘
           │ Output: ranked underserved outcomes
     ⏸ CHECKPOINT: Do these outcomes match what we heard?
           │
┌──────────▼───────────┐
│  Opportunity         │
│  Prioritizer         │  ← Also needs: quarterly strategy bets
│  /strategy/          │
└──────────┬───────────┘
           │ Output: ranked opportunity with rationale
     ⏸ CHECKPOINT: Is this the right bet for this quarter?
           │
┌──────────▼───────────┐
│  Strategy Narrative   │
│  Builder             │  ← Generates PRFAQ + Anti-Strategy
│  /strategy/          │
└──────────┬───────────┘
           │ Output: strategy document
     ⏸ CHECKPOINT: Does leadership align on this narrative?
           │
┌──────────▼───────────┐
│  User Story          │
│  Generator           │  ← Also needs: sprint capacity, backlog
│  /execution/         │
└──────────┬───────────┘
           │ Output: structured stories → push to Linear/Jira
     ⏸ CHECKPOINT: Are these the right stories to build first?
           │
┌──────────▼───────────┐
│  Rollout Sequence    │
│  Planner             │  ← Phases the stories into releases
│  /execution/         │
└──────────────────────┘
```

**Typical timeline:** 2-3 days (vs. 3-4 weeks manually)

**Why it's faster:** Not because thinking is skipped. Because the manual work of synthesizing research into structured findings, translating findings into strategy docs, decomposing strategy into stories, and formatting stories for tools — all of that is handled by the chain.

---

## Chain 2: Metric Alert → Experiment

Starts when a metric moves unexpectedly. Ends with a structured experiment plan.

```
Metric Diagnostic Engine → Assumption Mapper → Experiment Designer
```

**When to use:** A KPI drops (or spikes) and the team needs to understand why and test a response.

---

## Chain 3: Retro → Next Quarter

Starts with sprint retrospective data. Ends with themes for next quarter's roadmap.

```
Retrospective Synthesizer → Problem Space Mapper → Quarterly Theme Builder
```

**When to use:** End of quarter, synthesizing what the team learned into what comes next.

---

## How Checkpoints Work

Every `⏸ CHECKPOINT` is a mandatory human pause. The chain does not auto-advance.

At each checkpoint, the PM:
1. **Reviews** the output for accuracy and judgment
2. **Edits** anything that needs adjustment (edits feed back via Feedback Loops)
3. **Approves** to advance, or **redirects** with new input

Checkpoints exist because AI is excellent at transformation (turning data from one shape into another) but unreliable at judgment (deciding whether this is the *right* thing to do). The chain division of labor: AI transforms, humans judge.

---

## Building Your Own Chains

Any sequence of skills where one output logically feeds the next can become a chain. The rules:

1. **Output format of Skill A must match input expectations of Skill B.** This is why every skill specifies its output architecture — it's designed for composability.
2. **Place a checkpoint between every stage.** No exceptions. Autonomous multi-stage execution without human review produces compounding errors.
3. **Include context injection points.** Some skills in a chain need additional context beyond the upstream output (e.g., the User Story Generator needs sprint capacity in addition to the strategy narrative). Mark these clearly.
