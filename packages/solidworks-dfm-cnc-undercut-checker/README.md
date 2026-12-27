# 3-Axis CNC DFM Feature Checker (Tool-Access, Radii & L/D Ratios)

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**SOLIDWORKS CAD** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Machinists reject CAD models with sharp internal pocket corners, deep narrow slots (L/D > 6), or non-standard drill diameters.

## Engineering Context
Audits feature geometry tables for minimum internal fillet radii, pocket aspect ratios, and standard ISO/ANSI tap-drill sizes.

Key integrated APIs and concepts:
- `FeatureManager`
- `Body2`
- `Face2`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/solidworks-dfm-cnc-undercut-checker/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/check_cnc_dfm.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (FeatureManager, Body2)"]
    M --> O["Structured Artifacts (cnc_dfm_findings.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/solidworks-dfm-cnc-undercut-checker` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/solidworks-dfm-cnc-undercut-checker ~/.gemini/antigravity/skills/solidworks-dfm-cnc-undercut-checker
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/solidworks-dfm-cnc-undercut-checker .claude/skills/solidworks-dfm-cnc-undercut-checker
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/solidworks-dfm-cnc-undercut-checker ~/.codex/skills/solidworks-dfm-cnc-undercut-checker
```

## Usage Example

```bash
python .agents/skills/solidworks-dfm-cnc-undercut-checker/scripts/check_cnc_dfm.py --input .agents/skills/solidworks-dfm-cnc-undercut-checker/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/solidworks-dfm-cnc-undercut-checker/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/solidworks-dfm-cnc-undercut-checker/scripts/check_cnc_dfm.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/solidworks-dfm-cnc-undercut-checker/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/solidworks-dfm-cnc-undercut-checker/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
