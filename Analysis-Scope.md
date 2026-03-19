# Analysis Scope

Agent Smith has a deliberately narrow scope to ensure fast, token-efficient analysis focused on agent quality.

## What Gets Analyzed

### Primary Targets

| Location | Contents |
|----------|----------|
| `.claude/` | Main configuration directory |
| `.claude/settings.json` | Global settings and deny rules |
| `.claude/settings.local.json` | Local overrides |
| `.claude/commands/` | Custom slash commands |
| `.claudeignore` | Files to ignore |

### Root Instruction Files

| File | Purpose |
|------|---------|
| `CLAUDE.md` | Primary agent instructions |
| `INSTRUCTIONS.md` | Alternative instruction file |
| `AGENT.md` | Agent-specific instructions |
| `SYSTEM.md` | System-level instructions |
| `claude.md` (lowercase) | Also checked |

### Additional Config

- `hooks.json` — If present, validated for dangerous commands
- Command files in `.claude/commands/*.md`

## What is NOT Analyzed

Agent Smith intentionally ignores:

| Excluded | Reason |
|----------|--------|
| Application source code | Not agent configuration |
| `node_modules/` | Dependencies, not config |
| `vendor/` | External packages |
| Test files | Application tests |
| Build artifacts | Generated files |
| `.git/` | Version control internals |
| Database files | Runtime data |
| Log files | Runtime output |

## Why This Scope?

### Performance
Narrow scope = fast analysis. Full codebase scanning would be slow and expensive.

### Token Efficiency
Only analyzing agent config minimizes token usage, keeping costs low.

### Relevance
Agent Smith is about agent quality, not application code quality. Other tools handle code analysis.

### Accuracy
Focused scope means more accurate, relevant findings without noise from unrelated files.

## Remote Repository Analysis

When analyzing remote repositories:

```
/analyze-agent https://github.com/someone/their-agent
```

Agent Smith:
1. Clones/fetches the repository
2. Analyzes only the agent configuration files
3. Ignores application code
4. Provides the same focused analysis

## Path Analysis

When analyzing a specific path:

```
/analyze-agent /path/to/project
```

Agent Smith looks for agent config in that path, following the same scope rules.

## Customizing Scope

Currently, the analysis scope is fixed. Future versions may support:

- Custom include/exclude patterns
- Depth configuration
- File type filtering

See [[Roadmap]] for planned features.
