# Connector Architecture for AI-Powered Product Management

**Structured AI skills that plug into the tools PMs actually use.**

I'm an AI/ML engineer. I built this after watching product teams lose hours translating AI output into their actual workflow tools. The models are smart enough. The connection between the chat window and the project board was the broken part.

This repo contains the full skill library, prompt blueprints, and connector specifications.

---

## The Problem

Every PM I've worked alongside uses AI the same way:

1. Open a chat → paste context → write a prompt → get decent output
2. Open Linear/Jira/Notion → manually reformat everything → lose nuance
3. Next week → start from zero

Nothing compounds. Nothing transfers. Nothing gets smarter.

## The Fix: Three Design Principles

| Principle | What it does | Why it matters |
|---|---|---|
| **Read-Before-Write** | Skills pull current tool state before generating output | Recommendations account for reality, not a blank slate |
| **Structured Handoff** | Outputs match the target tool's data model | Stories arrive in Linear ready to work — no reformatting |
| **Feedback Loops** | PM edits feed back into skill calibration | System learns how your team actually works |

---

## Repo Structure

```
connector-architecture/
│
├── skills/                    # Prompt blueprints by lifecycle stage
│   ├── discovery/             # 8 skills — research → structured insights
│   ├── strategy/              # 7 skills — insights → directional decisions
│   ├── roadmapping/           # 6 skills — decisions → sequenced plans
│   ├── execution/             # 10 skills — plans → sprint-ready stories
│   ├── analysis/              # 9 skills — metrics → learning loops
│   └── communication/         # 6 skills — work → stakeholder narratives
│
├── connectors/                # Schema translators for PM tools
│   ├── linear.md              # Linear field mapping + push format
│   ├── jira.md                # Jira field mapping + push format
│   ├── notion.md              # Notion database mapping
│   └── amplitude.md           # Read-layer for behavioral data
│
├── docs/
│   ├── SOAR-framework.md      # The prompting methodology behind every skill
│   ├── decision-chains.md     # How to compose skills into workflows
│   └── calibration-guide.md   # Setting up feedback loops
│
└── README.md                  # You are here
```

## Quick Start

**1. Pick a skill.** Start with [`skills/execution/user-story-generator.md`](skills/execution/user-story-generator.md) — it's the most immediately useful.

**2. Fill in your context.** Replace the `[BRACKETED]` placeholders with your product, team, and tool details.

**3. Paste into Claude.** Copy the full prompt blueprint. The SOAR structure (Situation → Objective → Architecture → Review) handles the rest.

**4. Push to your tool.** Use the connector spec in `/connectors` to format output for your specific project management tool.

---

## Skill Index

### Discovery (8 skills)
| Skill | What it does | Input | Output |
|---|---|---|---|
| [JTBD Interview Synthesizer](skills/discovery/jtbd-synthesizer.md) | Extracts jobs, outcomes, and opportunity scores from transcripts | Raw interview transcripts | Structured job map with scored outcomes |
| [Behavioral Signal Analyzer](skills/discovery/behavioral-signal-analyzer.md) | Identifies patterns in quantitative user data | Amplitude/Mixpanel export or summary | Ranked behavioral patterns with confidence levels |
| [Market Landscape Scanner](skills/discovery/market-landscape-scanner.md) | Maps competitive positioning across custom dimensions | Competitor list + your positioning | Multi-dimensional positioning map + white space |
| [Assumption Mapper](skills/discovery/assumption-mapper.md) | Surfaces and ranks riskiest assumptions | Current strategy or PRD | Ranked assumption list with validation approaches |
| [User Persona Synthesizer](skills/discovery/persona-synthesizer.md) | Generates research-backed personas from mixed data | Interview + behavioral + survey data | Structured personas with evidence citations |
| [Problem Space Mapper](skills/discovery/problem-space-mapper.md) | Creates problem-solution landscape | Discovery findings | Visual problem taxonomy with opportunity zones |
| [Transcript Processor](skills/discovery/transcript-processor.md) | Extracts structured insights from raw transcripts | Interview/call transcripts | Tagged insights with themes and quotes |
| [Signal-to-Noise Filter](skills/discovery/signal-noise-filter.md) | Distinguishes actionable patterns from noise | Mixed research data | Filtered signal list with statistical confidence |

### Strategy (7 skills)
| Skill | What it does |
|---|---|
| [Opportunity Prioritization Engine](skills/strategy/opportunity-prioritizer.md) | Weighted RICE variant with timing and alignment factors |
| [Strategy Narrative Builder](skills/strategy/strategy-narrative.md) | PRFAQ format with mandatory Anti-Strategy section |
| [TAM/SAM/SOM Modeler](skills/strategy/tam-sam-som.md) | Market sizing with cited sources and assumption transparency |
| [Positioning Gap Analyzer](skills/strategy/positioning-gap.md) | Identifies defensible positioning moves |
| [Bet Sizing Framework](skills/strategy/bet-sizing.md) | Calibrates investment level to opportunity confidence |
| [Strategic Trade-off Matrix](skills/strategy/trade-off-matrix.md) | Makes implicit trade-offs explicit and debatable |
| [Competitive Moat Evaluator](skills/strategy/moat-evaluator.md) | Assesses durability of competitive advantages |

### Execution (10 skills)
| Skill | What it does |
|---|---|
| [User Story Generator](skills/execution/user-story-generator.md) | Structured stories mapped to tool schema |
| [Acceptance Criteria Writer](skills/execution/acceptance-criteria.md) | Given/When/Then with edge cases |
| [Technical Spec Drafter](skills/execution/technical-spec.md) | Engineering-ready specifications |
| [Design Brief Composer](skills/execution/design-brief.md) | Context-rich briefs for design partners |
| [Edge Case Identifier](skills/execution/edge-cases.md) | Systematic edge case discovery |
| [API Contract Sketcher](skills/execution/api-contract.md) | Draft API contracts from user stories |
| [QA Scenario Generator](skills/execution/qa-scenarios.md) | Test scenarios from acceptance criteria |
| [Launch Checklist Builder](skills/execution/launch-checklist.md) | Role-specific launch readiness checklists |
| [Feature Flag Strategist](skills/execution/feature-flags.md) | Rollout strategy with flag logic |
| [Rollout Sequence Planner](skills/execution/rollout-sequence.md) | Phased rollout plans with success gates |

### Roadmapping (6 skills)
| Skill | What it does |
|---|---|
| [Dependency Graph Generator](skills/roadmapping/dependency-graph.md) | Maps technical and business dependencies |
| [Resource-Aware Sequencer](skills/roadmapping/resource-sequencer.md) | Timelines that account for real capacity |
| [Quarterly Theme Builder](skills/roadmapping/quarterly-themes.md) | Strategic themes from opportunity backlog |
| [Capacity Constraint Modeler](skills/roadmapping/capacity-model.md) | What-if modeling for team changes |
| [Release Train Planner](skills/roadmapping/release-train.md) | Multi-team release coordination |
| [Stakeholder Alignment Mapper](skills/roadmapping/stakeholder-alignment.md) | Maps stakeholder priorities to roadmap items |

### Analysis (9 skills)
| Skill | What it does |
|---|---|
| [Metric Diagnostic Engine](skills/analysis/metric-diagnostic.md) | Hypothesizes why metrics moved + proposes experiments |
| [Experiment Designer](skills/analysis/experiment-designer.md) | Structured A/B test plans with power analysis |
| [Cohort Behavior Analyzer](skills/analysis/cohort-analyzer.md) | Behavioral differences across user cohorts |
| [Funnel Friction Detector](skills/analysis/funnel-friction.md) | Identifies and ranks conversion drop-off points |
| [Retention Pattern Mapper](skills/analysis/retention-patterns.md) | Maps retention curves to behavioral triggers |
| [Retrospective Synthesizer](skills/analysis/retro-synthesizer.md) | Cross-sprint pattern extraction |
| [A/B Test Interpreter](skills/analysis/ab-interpreter.md) | Statistical interpretation in plain language |
| [Churn Signal Predictor](skills/analysis/churn-signals.md) | Early warning indicators from behavioral data |
| [Feature Adoption Tracker](skills/analysis/feature-adoption.md) | Adoption curves with segment breakdowns |

### Communication (6 skills)
| Skill | What it does |
|---|---|
| [Executive Update Builder](skills/communication/exec-update.md) | Concise leadership updates with decision points |
| [Board Deck Narrator](skills/communication/board-narrative.md) | Strategic narrative for board-level audiences |
| [Engineering Brief Writer](skills/communication/eng-brief.md) | Technical context for engineering partners |
| [Cross-functional Alignment Doc](skills/communication/xfn-alignment.md) | Shared understanding across disciplines |
| [Customer-facing Changelog](skills/communication/changelog.md) | Release notes in human language |
| [Investor Narrative Crafter](skills/communication/investor-narrative.md) | Traction stories for fundraising context |

---

## The SOAR Framework

Every skill in this repo is built on the same prompting methodology:

```
S — SITUATION    Full persistent context. Product, market, users,
                 constraints, strategic priorities, team state.

O — OBJECTIVE    The analytical methodology to apply — not just
                 "what you want" but "how to think about it."

A — ARCHITECTURE Output structure. Sections, format, detail level,
                 downstream consumers. Makes output usable, not
                 just readable.

R — REVIEW       Self-assessment criteria. What would make this
                 wrong? What assumptions need surfacing?
```

Full documentation: [`docs/SOAR-framework.md`](docs/SOAR-framework.md)

---

## Decision Chains

Skills compose. The output of one becomes the input of the next.

```
Discovery-to-Sprint Chain:

  JTBD Synthesizer
       │
       ▼
  Opportunity Prioritizer
       │
       ▼
  Strategy Narrative Builder
       │
       ▼
  User Story Generator
       │
       ▼
  Rollout Sequence Planner

  ⏸ Human checkpoint between every stage.
  AI handles transformation. Humans handle judgment.
```

Full documentation: [`docs/decision-chains.md`](docs/decision-chains.md)

---

## Contributing

This library gets better with more practitioners using it and finding the gaps.

- **Use a skill and improve it?** Open a PR with your refinement.
- **Build a new skill?** Follow the SOAR template in `docs/SOAR-framework.md`.
- **Build a connector for a tool not listed?** Add it to `/connectors`.

One rule: **preserve the pedagogic layer.** Every skill should teach the methodology as it applies it. Output-only skills that skip the "why" won't be merged.

---

## License

MIT — use it, adapt it, build on it. Attribution appreciated but not required.

---

Built by an AI/ML engineer who sat close enough to product teams to see what was breaking — and cared enough to fix it.
