# Commands

Agent Smith provides 2 slash commands: one for analysis and one for scaffolding.

## `/analyze-agent`

**Full configuration analysis with interactive fix workflow** — The main command that analyzes, triages, and fixes your configuration.

```
/analyze-agent                          # Analyze current project
/analyze-agent /path/to/project         # Analyze local path
```

### Workflow

1. **Analyze** — Validates structure, scores all 7 pillars, measures tokens, rates instructions and extensions
2. **Save Report** — Writes full report to `AGENT_SMITH_REPORT.md`
3. **Triage** — Pick a category: Quick Wins, Recommended, or Advanced
4. **Decide** — For each finding: Yes (apply) / No (skip) / Custom instruction
5. **Execute** — Review the execution plan, confirm, and apply all changes

### What It Includes

This single command absorbs everything the previous specialized commands did:

| Capability | Previously | Now |
|------------|-----------|-----|
| Structure & syntax validation | `/validate-agent` | Phase 1: Discovery & Validation |
| Token measurement & optimization | `/audit-context` | Content Overview section |
| Instruction quality analysis | `/rate-instructions` | Instruction Clarity pillar detail |
| Command, agent, skill quality | `/optimize-commands` | Extension Quality Detail section |
| Auto-fix common issues | `/fix-agent` | Execution phase (Phase 7) |
| Quick ratings | `/quick-rate` | Pillar Scores table |

### Report Contents

- **Pillar Scores** — 7-pillar ratings with notes
- **Findings** — Categorized by severity (Critical, Important, Suggestions)
- **Content Overview** — File inventory with line counts, character counts, token estimates
- **Instruction Quality Detail** — Per-file scores (clarity, structure, completeness, efficiency, usefulness)
- **Extension Quality Detail** — Per-command/agent/skill ratings
- **Action Plan** — Items grouped by effort level (Quick Wins, Recommended, Advanced)

### Interactive Triage

After the report is saved and displayed, you choose what to address:

```
Which category do you want to address?
  A) Quick Wins     — Low-effort fixes
  B) Recommended    — Medium-effort improvements
  C) Advanced       — High-effort optimizations
  D) All categories — Walk through everything
  E) Done           — Just the report, no changes
```

For each item, you decide:
- **Yes** — Apply the fix
- **No** — Skip
- **Other** — Type a custom instruction

Then Agent Smith builds an **Execution Plan** showing all your decisions, asks for confirmation, and applies the changes.

---

## `/create-agent`

**Scaffold new configuration** — Generate an optimized starter template.

```
/create-agent
```

**Creates:**
- `.claude/` directory structure
- `settings.json` with security deny rules
- `CLAUDE.md` template
- `.claudeignore` (from .gitignore if available, or project-type defaults)
- Example command template

---

## Removed Commands

The following commands were consolidated into `/analyze-agent` in v1.5.0:

| Command | Absorbed Into |
|---------|--------------|
| `/quick-rate` | Pillar Scores table |
| `/audit-context` | Content Overview section |
| `/validate-agent` | Phase 1: Discovery & Validation |
| `/rate-instructions` | Instruction Clarity pillar |
| `/optimize-commands` | Extension Quality Detail |
| `/fix-agent` | Execution phase |
| `/agent-smith-version` | Phase 0: Version Check |

Previously removed in v1.0.0:

| Command | Reason |
|---------|--------|
| `/model-routing` | Model routing is not user-configurable in Claude Code |
| `/optimize-tools` | Built-in tool schemas are not user-modifiable |

Previously renamed (then consolidated):

| Old Name | Intermediate Name | Reason |
|----------|-------------------|--------|
| `/audit-tokens` | `/audit-context` | We measure user content, not total tokens |
| `/rate-prompts` | `/rate-instructions` | We analyze instructions, not system prompts |
