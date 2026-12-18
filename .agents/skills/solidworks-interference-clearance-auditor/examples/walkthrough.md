# Prompt Walkthrough: SOLIDWORKS Assembly Interference & Fastener Clearance Auditor

## Example User Prompt
> "Use `solidworks-interference-clearance-auditor` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `solidworks-interference-clearance-auditor` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/solidworks-interference-clearance-auditor/scripts/audit_assembly_clearance.py --input .agents/skills/solidworks-interference-clearance-auditor/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
