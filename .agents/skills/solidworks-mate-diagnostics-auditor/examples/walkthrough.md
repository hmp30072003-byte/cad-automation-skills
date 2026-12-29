# Prompt Walkthrough: SOLIDWORKS Assembly Mate Redundancy & Over-Defined Graph Auditor

## Example User Prompt
> "Use `solidworks-mate-diagnostics-auditor` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `solidworks-mate-diagnostics-auditor` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/solidworks-mate-diagnostics-auditor/scripts/audit_mate_graph.py --input .agents/skills/solidworks-mate-diagnostics-auditor/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
