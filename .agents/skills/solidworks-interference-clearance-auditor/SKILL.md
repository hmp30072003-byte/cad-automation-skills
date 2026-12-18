---
name: solidworks-interference-clearance-auditor
description: "SOLIDWORKS Assembly Interference & Fastener Clearance Auditor. Use when the user asks to automate solidworks assembly interference & fastener clearance auditor, run solidworks cad workflows (AssemblyDoc.ToolsCheckInterference2, InterferenceDetectionMgr), or generate validated engineering outputs (clearance_audit.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: solidworks_cad
  author: hmp30072003-byte
  version: "1.0.0"
---

# SOLIDWORKS Assembly Interference & Fastener Clearance Auditor

## Purpose
Hard interferences and insufficient wrench/bolt clearances slip into prototype builds when checks are skipped on late revisions.

## Engineering Context
Evaluates AABB/clearance bounding volumes and interference-detection outputs while filtering expected thread-fit exclusions.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `audit_assembly_clearance.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/audit_assembly_clearance.py`

| Flag | Description |
| --- | --- |
| `--clearance-json` | CLI parameter for `audit_assembly_clearance.py` |
| `--min-gap-mm` | CLI parameter for `audit_assembly_clearance.py` |
| `--dry-run` | CLI parameter for `audit_assembly_clearance.py` |
| `--output` | CLI parameter for `audit_assembly_clearance.py` |

Example invocation:
```bash
python .agents/skills/solidworks-interference-clearance-auditor/scripts/audit_assembly_clearance.py --input .agents/skills/solidworks-interference-clearance-auditor/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `clearance_audit.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
