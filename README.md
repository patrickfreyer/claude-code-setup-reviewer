# Claude Code Setup Reviewer

A comprehensive audit skill for [Claude Code](https://claude.ai/code) that reviews your entire configuration and produces a scored health report with actionable recommendations.

![Demo: 10 parallel agents auditing a Claude Code setup](DemoScreenshot.png)

## What it does

Dispatches **10 parallel review agents**, each specialized in one area of your Claude Code setup, then synthesizes all findings into a single report with a health score, maturity rating, and prioritized action items.

### Areas reviewed

| # | Agent | What it checks |
|---|-------|---------------|
| 1 | Skills Auditor | SKILL.md files, allowed-tools scoping, script references, overlaps |
| 2 | Commands Auditor | Slash command quality, MCP references, skill overlap |
| 3 | Rules Auditor | Contradictions, staleness, duplicates, secrets, context window cost |
| 4 | Plugins Auditor | Registry health, blocklist, orphaned plugins, marketplace freshness |
| 5 | MCP Servers Auditor | Connectivity, env vars, ghost servers, security |
| 6 | Settings Auditor | Permission scoping, hook wiring, env var security, JSON validity |
| 7 | CLAUDE.md Auditor | Global + project files, content placement, bloat detection |
| 8 | Terminal Auditor | Shell aliases, env vars, API key security, tool versions |
| 9 | Hooks Auditor | Wiring, orphaned scripts, automation opportunities |
| 10 | Best Practices Researcher | Web research from Anthropic docs and community guides |
| 11 | Synthesis Agent | Cross-cutting analysis, best practices benchmark, maturity rating |

### Report output

The final report includes:

- **Health Score** (X/10)
- **Maturity Rating** (Beginner / Intermediate / Advanced / Power User / Elite)
- **Findings by area** with severity levels (Critical / Improvement / Info)
- **Best Practices Scorecard** comparing your setup against official recommendations
- **Prioritized actions** grouped by effort (quick fix / moderate / strategic)

## Installation

### As a Claude Code skill

Copy the `SKILL.md` and `agents/` directory into your Claude Code skills:

```bash
mkdir -p ~/.claude/skills/review-setup
cp SKILL.md ~/.claude/skills/review-setup/
cp -r agents ~/.claude/skills/review-setup/
```

Then invoke with `/review-setup` in any Claude Code session.

### As a slash command

Alternatively, you can reference the skill from a command file:

```bash
# Create a command that invokes the skill
echo 'Run /review-setup' > ~/.claude/commands/review-setup.md
```

## How it works

1. **Phase 1**: The orchestrator dispatches agents 1-10 in parallel. Each agent reads its own instruction file (`agents/XX_name.md`) and works autonomously.
2. **Phase 2**: Once all agents return, the synthesis agent (`agents/11_synthesis.md`) receives all findings and produces the final report.
3. **Phase 3**: The report is presented to the user with offers to apply quick fixes or create reminders for larger items.

### Architecture

```
SKILL.md (orchestrator)
  |
  |-- dispatches in parallel -->
  |     agents/01_skills.md
  |     agents/02_commands.md
  |     agents/03_rules.md
  |     agents/04_plugins.md
  |     agents/05_mcp.md
  |     agents/06_settings.md
  |     agents/07_claudemd.md
  |     agents/08_terminal.md
  |     agents/09_hooks.md
  |     agents/10_best_practices.md
  |
  |-- then synthesizes -->
        agents/11_synthesis.md
```

Each agent file is a self-contained guidebook with:
- What to inspect
- What checks to run
- How to format findings

The orchestrator never reads agent files itself — it tells each agent to read its own guidebook and report back.

## Customization

### Adding a new review dimension

1. Create `agents/12_your_area.md` following the pattern of existing agents
2. Add a row to the dispatch table in `SKILL.md`
3. The synthesis agent will automatically incorporate findings from any new agents

### Adjusting severity thresholds

Edit `agents/11_synthesis.md` to change the maturity rating scale or scoring rubrics.

### Scoping the review

To skip certain areas, simply remove the corresponding agent dispatch from the orchestrator's Phase 1 instructions.

## Requirements

- Claude Code (CLI, desktop, or web)
- The best practices agent (Agent 10) benefits from web access for fetching latest documentation

## License

MIT
