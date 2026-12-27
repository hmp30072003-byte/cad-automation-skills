# Prompt Walkthrough: 3-Axis CNC DFM Feature Checker (Tool-Access, Radii & L/D Ratios)

## Example User Prompt
> "Use `solidworks-dfm-cnc-undercut-checker` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `solidworks-dfm-cnc-undercut-checker` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/solidworks-dfm-cnc-undercut-checker/scripts/check_cnc_dfm.py --input .agents/skills/solidworks-dfm-cnc-undercut-checker/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
