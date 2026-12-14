# SOLIDWORKS Parametric Dimension Table Updater & Rebuild Verifier

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**SOLIDWORKS CAD** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Updating global equations and sketch dimensions across part families frequently breaks mates or leaves unresolved rebuild errors.

## Engineering Context
Validates dimensional constraints, updates parameter tables via Parameter/EquationMgr, and checks ForceRebuild3 error flags.

Key integrated APIs and concepts:
- `ModelDoc2.Parameter`
- `EquationMgr`
- `ForceRebuild3`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/solidworks-parametric-design-table/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/update_parametric_table.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (ModelDoc2.Parameter, EquationMgr)"]
    M --> O["Structured Artifacts (rebuild_verification.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/solidworks-parametric-design-table` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/solidworks-parametric-design-table ~/.gemini/antigravity/skills/solidworks-parametric-design-table
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/solidworks-parametric-design-table .claude/skills/solidworks-parametric-design-table
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/solidworks-parametric-design-table ~/.codex/skills/solidworks-parametric-design-table
```

## Usage Example

```bash
python .agents/skills/solidworks-parametric-design-table/scripts/update_parametric_table.py --input .agents/skills/solidworks-parametric-design-table/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/solidworks-parametric-design-table/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/solidworks-parametric-design-table/scripts/update_parametric_table.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/solidworks-parametric-design-table/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/solidworks-parametric-design-table/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
