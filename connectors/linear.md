# Linear Connector

**Real Field Mappings & Schema Validation**

## Schema Target
The connector transforms AI output to match Linear's GraphQL input mutations. 

## Field Mappings
- `title` (String!) -> Extracted from AI `[Verb] + [Object]`
- `description` (String) -> Markdown body combining User Story + Acceptance Criteria + Edge Cases.
- `stateId` (UUID) -> Mapped from `state: Todo` -> `cb2...` (team-specific UUID)
- `priority` (Int) -> 0=No Priority, 1=Urgent, 2=High, 3=Medium, 4=Low. Ranked output maps directly.
- `teamId` (UUID!) -> Injected from workspace config.
- `labels` ([UUID]) -> String matching AI labels against `team.labels.nodes`.
- `estimate` (Int) -> `Complexity S/M/L` converted to `1/3/5` Fibonacci.

## Calibration Spec
Custom fields (like predefined epic relationships) are validated using the `Read-Before-Write` principle to fetch the `linear_epic_id` before mutation.
