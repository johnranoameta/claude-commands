# claude-commands

A personal collection of reusable [Claude Code](https://claude.ai/code) custom slash commands.

## What are custom slash commands?

Claude Code lets you save prompts as `.md` files in `~/.claude/commands/`. Once installed, you invoke them by typing `/command-name` in any Claude Code session. They work like built-in skills but are fully customisable.

## Installation

Clone this repo and copy (or symlink) the commands into your global Claude Code commands folder.

**Windows:**
```powershell
git clone https://github.com/johnranoameta/claude-commands.git "$env:USERPROFILE\claude-commands"
Copy-Item "$env:USERPROFILE\claude-commands\commands\*" "$env:USERPROFILE\.claude\commands\" -Force
```

**Mac / Linux:**
```bash
git clone https://github.com/johnranoameta/claude-commands.git ~/claude-commands
cp ~/claude-commands/commands/* ~/.claude/commands/
```

To stay up to date, `git pull` inside the repo and re-copy.

---

## Commands

### `/production-assessment`

Runs a full **production readiness and multi-customer assessment** of the current project.

Launches three parallel agents to audit the codebase across:
- Agent/feature system — what's hardcoded vs configurable, feature toggleability, scattered customer-specific values
- Auth, API routes, integrations — security findings, permission inconsistencies, error handling, env vars
- UI, database, i18n, deployment — navigation hardcoding, migration gaps, translation coverage, deployment infrastructure

**Output:** Two files written to `docs/` in the current project:
- `docs/production-readiness-assessment.md` — full markdown report with priority matrix
- `docs/production-readiness-assessment.html` — interactive HTML report with Mermaid diagrams and Chart.js radar chart

**Usage:** Open any project in Claude Code and type:
```
/production-assessment
```

---

## Adding new commands

1. Create a `.md` file in `commands/` describing what Claude should do
2. Commit and push
3. Copy the new file to `~/.claude/commands/`
