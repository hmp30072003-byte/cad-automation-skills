# Prompt Walkthrough: SOLIDWORKS Mass-Properties, CG Envelope & Inertia Tensor Checker

## Example User Prompt
> "Use `solidworks-mass-properties-cg-checker` to validate baseline parameters in dry-run mode, inspect
> the margins, and summarize whether the design gate passes."

## Agent Execution Flow
1. Agent triggers `solidworks-mass-properties-cg-checker` based on `SKILL.md` description match.
2. Agent executes:
   ```bash
   python .agents/skills/solidworks-mass-properties-cg-checker/scripts/check_mass_cg_envelope.py --input .agents/skills/solidworks-mass-properties-cg-checker/examples/sample-input.json --dry-run --output ./out
   ```
3. Agent parses the JSON output (`examples/sample-output.json` schema) and
   presents key engineering metrics, safety margins, and any flagged violations.
