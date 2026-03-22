# Commands

Agent Smith provides 9 slash commands organized into analysis and utility commands.

## Core Analysis Commands

### `/analyze-agent`

**Full comprehensive analysis** — The flagship command that rates your configuration across all 7 pillars.

```
/analyze-agent                          # Analyze current project
/analyze-agent /path/to/project         # Analyze local path
```

**Features:**
- Checks for updates before analysis (v1.2.0+)
- Ratings table (1-10 for each of 7 pillars)
- Issues categorized by severity (Critical, Important, Suggestions)
- Content overview with token estimates
- Interactive Action Plan with Accept/Reject/Defer checkboxes
- Optional: Save as `AGENT_SMITH_REPORT.md`

### `/quick-rate`

**Rapid assessment** — Get quick ratings without deep analysis.

```
/quick-rate
```

**Output includes:**
- Snapshot ratings across all pillars
- Quick checks table (✓/✗)
- Strengths and concerns
- Quick-win checklist

## Specialized Analysis Commands

### `/audit-context`

**Context efficiency focused** — Measure and optimize user-configurable content.

```
/audit-context
```

**Output includes:**
- Content inventory with token estimates
- Optimization opportunities with savings
- Duplication detection
- Clear scope disclaimer (measures user content, not system prompt)

### `/rate-instructions`

**Instruction quality deep-dive** — Improve CLAUDE.md and similar files.

```
/rate-instructions
```

**Evaluates on:**
- Clarity and structure
- Completeness
- Efficiency (references vs copies)
- Contradictions

### `/optimize-commands`

**Command, agent, and skill quality analysis** — Better extension design.

```
/optimize-commands
```

**Checks:**
- Commands: clear naming, $ARGUMENTS handling, output format, scope
- Agents: frontmatter validation, model choice, tool scoping, role clarity
- Skills: structure, frontmatter, activation triggers, security (external URLs)
- Redundancy between commands

## Utility Commands

### `/validate-agent`

**Quick validation checks** — Fast syntax and structure verification.

```
/validate-agent
```

**Checks:**
- JSON syntax in settings files
- File references exist
- .claudeignore exists and includes .git/
- hooks.json validity (if present)
- Dangerous shell commands
- MCP server configuration

**Output:** PASS/WARN/FAIL with detailed breakdown

### `/create-agent`

**Scaffold new configuration** — Generate optimized starter template.

```
/create-agent
```

**Creates:**
- `.claude/` directory structure
- `settings.json` with security deny rules
- `CLAUDE.md` template
- `.claudeignore` (from .gitignore if available, or project-type defaults)
- Example command template

### `/fix-agent`

**Auto-fix common issues** — Automatically repair problems.

```
/fix-agent
```

**Fixes:**
- Missing `.claudeignore` (creates from .gitignore)
- Missing `.git/` pattern
- Missing security deny rules
- JSON syntax errors
- Structure issues

Always shows changes before applying. Flags dangerous items for manual review.

### `/agent-smith-version`

**Version and update check** — Check installed version and update if available.

```
/agent-smith-version
```

**Features:**
- Displays current installed version
- Fetches latest version from GitHub
- Shows changelog between versions if update available
- Interactive prompt to update (runs `git pull && ./install.sh`)
- Detects development versions (local > remote)

## Command Comparison

| Command | Speed | Depth | Output |
|---------|-------|-------|--------|
| `/analyze-agent` | Medium | Deep | Full report with action plan |
| `/quick-rate` | Fast | Surface | Quick ratings |
| `/audit-context` | Medium | Focused | Token analysis |
| `/rate-instructions` | Medium | Focused | Instruction quality |
| `/optimize-commands` | Medium | Focused | Command, agent, and skill quality |
| `/validate-agent` | Fast | Syntax | PASS/WARN/FAIL |
| `/create-agent` | Fast | N/A | New configuration |
| `/fix-agent` | Medium | Deep | Auto-repairs |
| `/agent-smith-version` | Fast | N/A | Version info + update |

## Removed Commands

The following commands were removed in v1.0.0:

| Command | Reason |
|---------|--------|
| `/model-routing` | Model routing is not user-configurable in Claude Code |
| `/optimize-tools` | Built-in tool schemas are not user-modifiable |

## Renamed Commands

| Old Name | New Name | Reason |
|----------|----------|--------|
| `/audit-tokens` | `/audit-context` | We measure user content, not total tokens |
| `/rate-prompts` | `/rate-instructions` | We analyze instructions, not system prompts |
