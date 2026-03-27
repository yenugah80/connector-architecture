# Connector Architecture

The intelligent bridge between where PMs think (AI chat windows) and where they work (project boards). Because AI output shouldn't die in a copy-paste.

## Quick Start

1. **Review the Core Philosophy**: Read about our [Design Decisions](docs/design-decisions.md) (Read-Before-Write, Structured Handoff, Feedback Loops).
2. **Setup Connectors**: Map your [Linear](connectors/linear.md), [Jira](connectors/jira.md), or [Notion](connectors/notion.md) fields.
3. **Run a Skill**: Copy a prompt blueprint (like the [User Story Generator](skills/execution/user-story-generator.md)) into Claude/ChatGPT and see the structured output.

## Skill Index (3 Active, 43 In Development)

| Domain | Skill | Status |
|---|---|---|
| **Discovery** | [JTBD Synthesizer](skills/discovery/jtbd-synthesizer.md) | Active |
| **Strategy** | [Opportunity Prioritizer](skills/strategy/opportunity-prioritizer.md) | Active |
| **Execution** | [User Story Generator](skills/execution/user-story-generator.md) | Active |
| Discovery | Competitive Positioning Analyzer | Coming |
| Discovery | User Interview Theme Extractor | Coming |
| Discovery | Customer Interview Prep | Coming |
| Discovery | Churn Analysis Synthesizer | Coming |
| Discovery | Voice of Customer Dashboarder | Coming |
| Strategy | Pricing Model Simulator | Coming |
| Strategy | OKR Cascade Mapper | Coming |
| Strategy | Feature Flag Rule Configurator | Coming |
| Strategy | MVP Scope Reducer | Coming |
| Strategy | Growth Funnel Optimizer | Coming |
| Strategy | Cross-Team Alignment Drafter | Coming |
| Strategy | Go-To-Market Checklist | Coming |
| Execution | Sprint Retrospective Synthesizer | Coming |
| Execution | Bug Triage Assistant | Coming |
| Execution | Epic Breakdown Assistant | Coming |
| Execution | Story Point Estimator | Coming |
| Execution | Daily Standup Summarizer | Coming |
| Execution | Dependency Mapper | Coming |
| Analysis | Technical Debt Quantifier | Coming |
| Analysis | Metric Anomaly Explainer | Coming |
| Analysis | A/B Test Hypothesis Generator | Coming |
| Analysis | App Store Review Analyzer | Coming |
| Analysis | Engineering Capacity Modeler | Coming |
| Roadmapping | Rollout Plan Architect | Coming |
| Roadmapping | Theme & Objective Mapper | Coming |
| Roadmapping | End-of-Quarter Review Synthesizer | Coming |
| Roadmapping | Competitor Feature Mapper | Coming |
| Roadmapping | Stakeholder Impact Scorer | Coming |
| Communication | Release Notes Generator | Coming |
| Communication | Internal FAQ Constructor | Coming |
| Communication | Product Marketing Brief Builder | Coming |
| Communication | Stakeholder Update Drafter | Coming |
| Communication | Product Hunt Launch Copywriter | Coming |
| Communication | Beta Tester Outreach Automator | Coming |
| Communication | API Documentation Assistant | Coming |
| Compliance | Data Privacy Impact Scorer | Coming |
| Compliance | Non-Functional Requirement Extractor | Coming |
| Compliance | Technical Feasibility Prober | Coming |
| Compliance | Contract/SLA Obligation Mapper | Coming |
| Compliance | Legal Review Flagging System | Coming |
| Compliance | Accessibility Audit Checklist | Coming |
| QA | UAT Script Generator | Coming |
| Ops | Product Analytics Dashboard Config | Coming |

## Contributing: The Pedagogic-First Rule

We welcome contributions! However, all contributions must follow the **Pedagogic-First Rule**:
Code and prompts must prioritize readability and explanation over raw efficiency. This repo is designed to *teach* engineering primitives to PMs and PM workflows to engineers. Document the "why" behind every field mapping. If an AI prompt uses a specific constraint, explain the common failure mode it prevents.
