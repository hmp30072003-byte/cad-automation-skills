# SOLIDWORKS Mass-Properties, CG Envelope & Inertia Tensor Checker

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**SOLIDWORKS CAD** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Robotics and aerospace subassemblies break payload and CG envelopes when material overrides or wall-thickness edits go unchecked.

## Engineering Context
Computes total mass, combined center of gravity, and parallel-axis shifted inertia tensor against target envelope bounds.

Key integrated APIs and concepts:
- `ModelDocExtension.CreateMassProperty2`
- `MassProperty`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/solidworks-mass-properties-cg-checker/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/check_mass_cg_envelope.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (ModelDocExtension.CreateMassProperty2, MassProperty)"]
    M --> O["Structured Artifacts (mass_cg_report.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/solidworks-mass-properties-cg-checker` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/solidworks-mass-properties-cg-checker ~/.gemini/antigravity/skills/solidworks-mass-properties-cg-checker
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/solidworks-mass-properties-cg-checker .claude/skills/solidworks-mass-properties-cg-checker
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/solidworks-mass-properties-cg-checker ~/.codex/skills/solidworks-mass-properties-cg-checker
```

## Usage Example

```bash
python .agents/skills/solidworks-mass-properties-cg-checker/scripts/check_mass_cg_envelope.py --input .agents/skills/solidworks-mass-properties-cg-checker/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/solidworks-mass-properties-cg-checker/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/solidworks-mass-properties-cg-checker/scripts/check_mass_cg_envelope.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/solidworks-mass-properties-cg-checker/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/solidworks-mass-properties-cg-checker/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
