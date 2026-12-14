# Prompt Walkthrough: SOLIDWORKS Parametric Dimension Table Updater & Rebuild Verifier

## Example User Prompt
> "Use `solidworks-parametric-design-table` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `solidworks-parametric-design-table` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/solidworks-parametric-design-table/scripts/update_parametric_table.py --input .agents/skills/solidworks-parametric-design-table/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
