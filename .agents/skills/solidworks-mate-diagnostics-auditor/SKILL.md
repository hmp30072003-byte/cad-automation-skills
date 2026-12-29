---
name: solidworks-mate-diagnostics-auditor
description: "SOLIDWORKS Assembly Mate Redundancy & Over-Defined Graph Auditor. Use when the user asks to automate solidworks assembly mate redundancy & over-defined graph auditor, run solidworks cad workflows (Mate2, AssemblyDoc.GetMates, Feature.GetErrorCode2), or generate validated engineering outputs (mate_graph_audit.json)."
license: MIT
compatibility: "Antigravity, Claude Code, OpenAI Codex (Python 3.10+)"
metadata:
  track: solidworks_cad
  author: hmp30072003-byte
  version: "1.0.0"
---

# SOLIDWORKS Assembly Mate Redundancy & Over-Defined Graph Auditor

## Purpose
Circular mate loops and redundant concentric/coincident mates cause slow assembly rebuilds and sudden red-mate explosions.

## Engineering Context
Builds a component-mate bipartite graph, detects cycles and zero-DOF over-constraints, and flags risky cross-subassembly external references.

## Step-by-Step Usage Instructions
1. **Inspect inputs and references**: Read `references/api-cheatsheet.md` and
   `examples/sample-input.json` before invoking the script.
2. **Validate in dry-run / mock mode first**: Run `audit_mate_graph.py` with `--dry-run`
   to verify parameter bounds, schema compliance, and expected output files without
   consuming floating CAE/MATLAB licenses.
3. **Execute live backend (when licensed tool is available)**: Omit `--dry-run` only
   after confirming an active host license and backing up target project files.
4. **Audit outputs**: Inspect generated JSON/CSV artifacts and report pass/fail margins.

## CLI Argument Specifications
Script path: `scripts/audit_mate_graph.py`

| Flag | Description |
| --- | --- |
| `--mates-json` | CLI parameter for `audit_mate_graph.py` |
| `--dry-run` | CLI parameter for `audit_mate_graph.py` |
| `--output` | CLI parameter for `audit_mate_graph.py` |

Example invocation:
```bash
python .agents/skills/solidworks-mate-diagnostics-auditor/scripts/audit_mate_graph.py --input .agents/skills/solidworks-mate-diagnostics-auditor/examples/sample-input.json --dry-run --output ./out
```

## Expected Outputs
- `mate_graph_audit.json`

## Safety Boundaries
- Always start with `--dry-run` when validating untrusted inputs or running in CI.
- Never overwrite source CAD/FEA/Simulink model files in place; write artifacts to a
  dedicated `--output` directory.
- Reject non-physical parameters (negative loads, zero denominators, inverted
  temperature bounds) before invoking external engine APIs.
- Never embed proprietary license keys, server hostnames, or credentials in outputs.
