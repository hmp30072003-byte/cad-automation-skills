---
name: solidworks-dfm-cnc-undercut-checker
description: "3-Axis CNC DFM Feature Checker (Tool-Access, Radii & L/D Ratios). Use when the user asks to automate 3-axis cnc dfm feature checker (tool-access, radii & l/d ratios), run solidworks cad workflows (FeatureManager, Body2, Face2), or generate validated engineering outputs (cnc_dfm_findings.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: solidworks_cad
  author: hmp30072003-byte
  version: "1.0.0"
---

# 3-Axis CNC DFM Feature Checker (Tool-Access, Radii & L/D Ratios)

## Purpose
Machinists reject CAD models with sharp internal pocket corners, deep narrow slots (L/D > 6), or non-standard drill diameters.

## Engineering Context
Audits feature geometry tables for minimum internal fillet radii, pocket aspect ratios, and standard ISO/ANSI tap-drill sizes.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `check_cnc_dfm.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/check_cnc_dfm.py`

| Flag | Description |
| --- | --- |
| `--features-json` | CLI parameter for `check_cnc_dfm.py` |
| `--min-radius-mm` | CLI parameter for `check_cnc_dfm.py` |
| `--max-ld` | CLI parameter for `check_cnc_dfm.py` |
| `--dry-run` | CLI parameter for `check_cnc_dfm.py` |
| `--output` | CLI parameter for `check_cnc_dfm.py` |

Example invocation:
```bash
python .agents/skills/solidworks-dfm-cnc-undercut-checker/scripts/check_cnc_dfm.py --input .agents/skills/solidworks-dfm-cnc-undercut-checker/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `cnc_dfm_findings.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
