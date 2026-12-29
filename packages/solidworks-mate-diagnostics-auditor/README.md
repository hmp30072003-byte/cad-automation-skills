# SOLIDWORKS Assembly Mate Redundancy & Over-Defined Graph Auditor

An Open Agent Skills (`agentskills.io`) compliant engineering automation skill for
**SOLIDWORKS CAD** workflows, compatible with **Google Antigravity**, **Claude Code**,
and **OpenAI Codex**.

## Problem Statement
Circular mate loops and redundant concentric/coincident mates cause slow assembly rebuilds and sudden red-mate explosions.

## Engineering Context
Builds a component-mate bipartite graph, detects cycles and zero-DOF over-constraints, and flags risky cross-subassembly external references.

Key integrated APIs and concepts:
- `Mate2`
- `AssemblyDoc.GetMates`
- `Feature.GetErrorCode2`

## Architecture

```mermaid
flowchart LR
    U[Engineer / Coding Agent] -->|Prompt triggers SKILL.md| S[".agents/skills/solidworks-mate-diagnostics-auditor/SKILL.md"]
    S -->|CLI + JSON/Args| P["scripts/audit_mate_graph.py"]
    P -->|--dry-run| M["Deterministic Python Physics / Mock Kernel"]
    P -->|live mode| E["Vendor API (Mate2, AssemblyDoc.GetMates)"]
    M --> O["Structured Artifacts (mate_graph_audit.json)"]
    E --> O
    O --> T["pytest CI Verification"]
```

## Quick Install

### Google Antigravity
Copy `.agents/skills/solidworks-mate-diagnostics-auditor` into your project `.agents/skills/` or global
`~/.gemini/antigravity/skills/` directory:
```bash
cp -r .agents/skills/solidworks-mate-diagnostics-auditor ~/.gemini/antigravity/skills/solidworks-mate-diagnostics-auditor
```

### Claude Code
Copy the skill folder into your repository's `.claude/skills/` or user
`~/.claude/skills/` directory:
```bash
mkdir -p .claude/skills && cp -r .agents/skills/solidworks-mate-diagnostics-auditor .claude/skills/solidworks-mate-diagnostics-auditor
```

### OpenAI Codex
Codex natively discovers `.agents/skills/<skill-name>/SKILL.md` at the repository
root or under `$CODEX_HOME/skills/`:
```bash
mkdir -p ~/.codex/skills && cp -r .agents/skills/solidworks-mate-diagnostics-auditor ~/.codex/skills/solidworks-mate-diagnostics-auditor
```

## Usage Example

```bash
python .agents/skills/solidworks-mate-diagnostics-auditor/scripts/audit_mate_graph.py --input .agents/skills/solidworks-mate-diagnostics-auditor/examples/sample-input.json --dry-run --output ./out
```

Run the license-free CI test suite:
```bash
pytest -v
```

## Repository Structure
- `.agents/skills/solidworks-mate-diagnostics-auditor/SKILL.md` — Open Agent Skills specification and safety boundaries
- `.agents/skills/solidworks-mate-diagnostics-auditor/scripts/audit_mate_graph.py` — Parameterized Python CLI with `--dry-run`
- `.agents/skills/solidworks-mate-diagnostics-auditor/references/api-cheatsheet.md` — API & parameter reference table
- `.agents/skills/solidworks-mate-diagnostics-auditor/examples/` — Sample inputs, outputs, and prompt walkthrough
- `tests/` — `pytest` unit test suite running without proprietary licenses
- `.github/workflows/ci.yml` — Automated linting, `SKILL.md` schema check, and `pytest` CI

## License
MIT License — see [LICENSE](LICENSE).
