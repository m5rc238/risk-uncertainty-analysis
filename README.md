# Risk & Uncertainty Analysis

An open [Agent Skill](https://agentskills.io) for navigating high-stakes, ambiguous, or novel decisions by mapping uncertainty, surfacing blind spots, and stress-testing plans before committing resources.

Compatible with **Claude Code**, **Cursor**, **Codex CLI**, **Gemini CLI / Antigravity**, and other `SKILL.md`-compatible LLM agents.

## What It Does

- **Matches rigor to stakes:** Separates reversible *two-way doors* from costly *one-way doors* so low-stakes choices aren't over-engineered.
- **Converts uncertainty into action:** Splits *reducible uncertainty* (research spikes, prototypes) from *irreducible uncertainty* (buffers, optionality, tripwires).
- **Selects one right-sized lens:** Picks from **Rumsfeld Matrix**, **Pre-Mortem**, **Inversion**, or **Sensitivity & Scenario Check** instead of dumping bloated templates.
- **Stays out of the way:** Explicitly avoids triggering on routine tasks, factual lookups, or early creative brainstorming.

## Installation

### Using `skills` CLI (recommended)

```bash
npx skills add m5rc238/risk-uncertainty-analysis
```

### Manual Installation

Clone or copy this repository into your agent's skills directory:

- **Claude Code:** `~/.claude/skills/risk-uncertainty-analysis` (or `.claude/skills/risk-uncertainty-analysis` in a project)
- **Cursor:** `~/.cursor/skills/risk-uncertainty-analysis` (or `.cursor/skills/risk-uncertainty-analysis`)
- **Codex CLI:** `~/.codex/skills/risk-uncertainty-analysis` (or `.codex/skills/risk-uncertainty-analysis`)
- **Antigravity / `.agents`:** `~/.gemini/config/skills/risk-uncertainty-analysis` (or `.agents/skills/risk-uncertainty-analysis`)

## Structure

```text
risk-uncertainty-analysis/
├── SKILL.md                 # Core skill definition (YAML frontmatter + instructions)
├── references/
│   └── examples.md          # Calibrated worked examples
├── README.md
└── LICENSE
```

## License

MIT
