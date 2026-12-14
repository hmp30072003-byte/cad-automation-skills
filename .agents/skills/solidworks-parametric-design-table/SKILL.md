---
name: solidworks-parametric-design-table
description: "SOLIDWORKS Parametric Dimension Table Updater & Rebuild Verifier. Use when the user asks to automate solidworks parametric dimension table updater & rebuild verifier, run solidworks cad workflows (ModelDoc2.Parameter, EquationMgr, ForceRebuild3), or generate validated engineering outputs (rebuild_verification.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: solidworks_cad
  author: hmp30072003-byte
  version: "1.0.0"
---

# SOLIDWORKS Parametric Dimension Table Updater & Rebuild Verifier

## Purpose
Updating global equations and sketch dimensions across part families frequently breaks mates or leaves unresolved rebuild errors.

## Engineering Context
Validates dimensional constraints, updates parameter tables via Parameter/EquationMgr, and checks ForceRebuild3 error flags.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `update_parametric_table.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/update_parametric_table.py`

| Flag | Description |
| --- | --- |
| `--params-csv` | CLI parameter for `update_parametric_table.py` |
| `--constraints-json` | CLI parameter for `update_parametric_table.py` |
| `--dry-run` | CLI parameter for `update_parametric_table.py` |
| `--output` | CLI parameter for `update_parametric_table.py` |

Example invocation:
```bash
python .agents/skills/solidworks-parametric-design-table/scripts/update_parametric_table.py --input .agents/skills/solidworks-parametric-design-table/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `rebuild_verification.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
