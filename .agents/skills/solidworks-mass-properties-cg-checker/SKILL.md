---
name: solidworks-mass-properties-cg-checker
description: "SOLIDWORKS Mass-Properties, CG Envelope & Inertia Tensor Checker. Use when the user asks to automate solidworks mass-properties, cg envelope & inertia tensor checker, run solidworks cad workflows (ModelDocExtension.CreateMassProperty2, MassProperty), or generate validated engineering outputs (mass_cg_report.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: solidworks_cad
  author: hmp30072003-byte
  version: "1.0.0"
---

# SOLIDWORKS Mass-Properties, CG Envelope & Inertia Tensor Checker

## Purpose
Robotics and aerospace subassemblies break payload and CG envelopes when material overrides or wall-thickness edits go unchecked.

## Engineering Context
Computes total mass, combined center of gravity, and parallel-axis shifted inertia tensor against target envelope bounds.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `check_mass_cg_envelope.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/check_mass_cg_envelope.py`

| Flag | Description |
| --- | --- |
| `--components-json` | CLI parameter for `check_mass_cg_envelope.py` |
| `--max-mass-kg` | CLI parameter for `check_mass_cg_envelope.py` |
| `--dry-run` | CLI parameter for `check_mass_cg_envelope.py` |
| `--output` | CLI parameter for `check_mass_cg_envelope.py` |

Example invocation:
```bash
python .agents/skills/solidworks-mass-properties-cg-checker/scripts/check_mass_cg_envelope.py --input .agents/skills/solidworks-mass-properties-cg-checker/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `mass_cg_report.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
