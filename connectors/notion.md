# Notion Connector

**Database Property & Block Mapping**

## Schema Target
Notion requires deep structural definitions matching its internal block model. AI paragraphs must be parsed into Notion API Block objects.

## Property Mappings (Databases)
- `Title` (title): The core item name.
- `Status` (status): Maps to exact string names like "Not started", "In progress".
- `Tags` (multi_select): Color-coded labels derived from AI output (e.g., `feature-area`).
- `RICE Score` (number): Numerical value injected from the Prioritizer skill.
- `Related Epic` (relation): Array of page IDs mapped via a search pre-flight.

## Page Mapping (Blocks)
- AI Markdown `## Headers` -> `heading_2`
- AI Lists `- Item` -> `bulleted_list_item`
- AI Text with **bold** -> `rich_text` with `annotations: {"bold": true}`
