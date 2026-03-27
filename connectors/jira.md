# Jira Connector

**Field Mapping for Atlassian REST API (v3)**

## Schema Target
Maps structured JSON output from AI into Jira's strict `Issue Link` and `CustomField` constraints.

## Field Mappings
- `summary` -> Derived from AI `Title` (max 255 chars)
- `description` -> Atlassian Document Format (ADF) converted from AI Markdown.
- `issuetype` -> `{"id": "10001"}` (Story) vs `{"id": "10000"}` (Epic).
- `customfield_10016` (Story Points) -> Extracted from Effort/Complexity block.
- `customfield_10014` (Epic Link) -> Mapped dynamically during "Read-Before-Write" lookup.
- `priority` -> Mapped from weighted RICE rank to P1-P5.
- `components` -> Extracted from target technical architectures.

## Calibration Patterns
Because every Jira instance has unique custom fields, the connector runs a pre-flight schema fetch to validate field IDs prior to submission.
