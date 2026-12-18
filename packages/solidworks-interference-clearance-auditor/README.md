# SOLIDWORKS Assembly Interference & Fastener Clearance Auditor

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**SOLIDWORKS CAD** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Hard interferences and insufficient wrench/bolt clearances slip into prototype builds when checks are skipped on late revisions.

## Engineering Context
Evaluates AABB/clearance bounding volumes and interference-detection outputs while filtering expected thread-fit exclusions.

Key integrated APIs and concepts:
- `AssemblyDoc.ToolsCheckInterference2`
- `InterferenceDetectionMgr`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/solidworks-interference-clearance-auditor/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/audit_assembly_clearance.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (AssemblyDoc.ToolsCheckInterference2, InterferenceDetectionMgr)"]
    M --> O["Structured Artifacts (clearance_audit.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/solidworks-interference-clearance-auditor` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/solidworks-interference-clearance-auditor ~/.gemini/antigravity/skills/solidworks-interference-clearance-auditor
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/solidworks-interference-clearance-auditor .claude/skills/solidworks-interference-clearance-auditor
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/solidworks-interference-clearance-auditor ~/.codex/skills/solidworks-interference-clearance-auditor
```

## Usage Example

```bash
python .agents/skills/solidworks-interference-clearance-auditor/scripts/audit_assembly_clearance.py --input .agents/skills/solidworks-interference-clearance-auditor/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/solidworks-interference-clearance-auditor/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/solidworks-interference-clearance-auditor/scripts/audit_assembly_clearance.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/solidworks-interference-clearance-auditor/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/solidworks-interference-clearance-auditor/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
