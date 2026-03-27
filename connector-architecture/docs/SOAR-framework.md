# The SOAR Prompting Framework

**The methodology behind every skill in this repo.**

---

## Why SOAR Exists

Most AI prompting advice boils down to "be specific." That's true but useless — like telling a chef "use good ingredients."

SOAR is a structural framework for professional knowledge work where methodological rigor matters more than creative flair. It was designed for product management but applies to any discipline where outputs need to be structured, defensible, and consumable by downstream tools or people.

---

## The Four Components

### S — Situation

The full context an AI needs to produce work-quality output. Not a one-liner. A persistent context document.

**What belongs here:**
- Product description (what it does, who it's for)
- Target user segments (with enough detail to distinguish them)
- Current strategic priorities (this quarter's bets)
- Team constraints (capacity, technical debt, dependencies)
- Tool environment (what project management and analytics tools are in use)
- Recent decisions (what was just shipped, what was just killed, why)

**Why it matters:** Every AI session that starts without Situation is improvising on a blank stage. The output might sound smart but it won't be grounded in your reality. Context isn't background — it's the foundation every other component builds on.

**Practical tip:** Write your Situation once. Save it. Update it monthly or when something significant changes. Paste it at the top of every skill prompt. This is the "persistent context" that eliminates the blank-slate problem.

---

### O — Objective

Not just *what* you want — *which analytical framework* you want applied to get it.

**Weak objective:**
"Analyze our competitors."

**Strong objective:**
"Apply multi-dimensional competitive positioning analysis across five dimensions: distribution strategy, pricing architecture, integration ecosystem, switching cost structure, and value narrative. Rank positioning opportunities by defensibility and time-to-execute."

**Why it matters:** A vague objective lets the AI choose its own methodology — which might be shallow, generic, or inconsistent with how your team thinks. A strong objective encodes the intellectual rigor you'd expect from a senior practitioner. It's the difference between asking a junior analyst to "look into this" and giving a senior strategist a specific analytical brief.

**Practical tip:** If you can't name the framework you want applied, that's a signal you need to clarify your own thinking first. SOAR doesn't just structure the AI's work — it structures yours.

---

### A — Architecture

The output structure: sections, format, detail level, audience, and downstream consumers.

**What belongs here:**
- Required sections and their order
- Data format (tables, ranked lists, narrative prose, structured fields)
- Detail calibration (executive summary vs. deep technical spec)
- Downstream consumer (who or what tool will use this output?)
- Tagging requirements (confidence levels, evidence sources, segments)

**Why it matters:** Unstructured output is unusable output. When a skill produces a wall of prose, the PM spends twenty minutes extracting the three things that matter. Architecture front-loads that extraction — the AI outputs what you need, in the shape you need it, ready for its destination.

**Practical tip:** Always specify your downstream consumer. "This output will be pasted into a Slack message for the engineering lead" produces fundamentally different Architecture than "This output will feed into the User Story Generator skill."

---

### R — Review

The self-assessment criteria that force the AI to evaluate its own output.

**What belongs here:**
- Reliability flags (where is the output most assumption-dependent?)
- Sensitivity analysis (if input X changes by 20%, does the conclusion change?)
- Missing evidence (what additional data would strengthen this?)
- Counterarguments (what's the strongest case against this recommendation?)
- Confidence calibration (which parts are high-confidence vs. speculative?)

**Why it matters:** AI without Review produces confident output regardless of evidence quality. Review introduces epistemic honesty — the output tells you not just what it thinks, but how much you should trust what it thinks. This is the difference between a junior analyst who gives you an answer and a senior advisor who gives you an answer *with the caveats that matter*.

**Practical tip:** The best Review prompts ask: "What would make this wrong?" That single question surfaces more useful information than ten positive refinements.

---

## SOAR in Practice: Template

```
SITUATION:
[Paste your persistent context document]
[Add any session-specific context]

OBJECTIVE:
[Name the framework or methodology to apply]
[Specify what to extract, analyze, or generate]
[Define the analytical dimensions or criteria]

ARCHITECTURE:
[List required output sections]
[Specify format for each section]
[Name the downstream consumer — tool, person, or next skill]
[Define tagging or metadata requirements]

REVIEW:
[Ask: what assumptions is this built on?]
[Ask: what would make this wrong?]
[Ask: where is confidence lowest?]
[Ask: what additional input would improve this?]
```

---

## Common Mistakes

**Skipping Situation because "the AI knows what I mean."**
It doesn't. It guesses. And its guesses diverge from your reality in ways you won't notice until the output is already in a document.

**Writing Objectives as desired outcomes instead of analytical approaches.**
"Give me a good roadmap" is an outcome. "Apply resource-aware sequencing that accounts for dependencies, team capacity, and learning curves" is an approach. The second produces dramatically better results.

**Forgetting Architecture for "quick" tasks.**
Even a "quick competitive analysis" benefits from specifying: how many competitors, which dimensions, table or prose, and who's reading it. Sixty seconds of Architecture saves fifteen minutes of reformatting.

**Treating Review as optional.**
Review is the difference between output you act on and output you should question. Skip it at your own risk.

---

## How SOAR Relates to the Skill Library

Every skill in `/skills/` is a pre-built SOAR prompt with the Objective, Architecture, and Review components already defined. The PM only needs to fill in the Situation (their specific product context) and any session-specific inputs.

This means you don't need to master SOAR to use the skills. But if you want to build your own skills — or modify existing ones — understanding SOAR is essential.
